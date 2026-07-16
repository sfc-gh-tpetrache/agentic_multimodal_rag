# Multimodal RAG Cortex Agent

A reusable pattern for building **multimodal Retrieval-Augmented Generation** over image- and table-heavy PDFs, surfaced as a **Cortex Agent** in **CoWork**. A single notebook provisions the whole pipeline: it paginates PDFs into per-page images, embeds each page with a multimodal model, OCRs each page for exact-token search, indexes both in a hybrid Cortex Search Service, and wires it to a Cortex Agent that answers questions with citations and the source page image.

## Why this approach for image/table-heavy PDFs

Classic text-only RAG chunks a document's extracted text. That works for prose but loses the information that lives in **charts, tables, and figures** — exactly the content that dominates financial filings, scientific papers, and slide decks. OCR alone often mangles multi-column tables and dense numeric grids.

This pipeline keeps both signals:

- **Page-as-image + multimodal embedding** — each page is rendered to a PNG and embedded with `voyage-multimodal-3`. The visual layout of a table or chart is captured directly, so a query can retrieve the right page even when OCR would have garbled it.
- **OCR text (LAYOUT mode)** — `AI_PARSE_DOCUMENT` extracts structured, reading-order text per page for precise keyword matching.

The result: questions phrased semantically ("operating expenses trend") and questions needing exact tokens ("R&D line item Q3 2024") both land on the correct page.

## Pipeline architecture

```mermaid
flowchart TD
    raw["Raw PDFs (@stage/raw_pdf)"] --> split["Split into per-page PDF + PNG"]
    split --> pngs["paged_image/*.png"]
    split --> pdfs["paged_pdf/*.pdf"]
    pngs --> vec["Image vectors: AI_EMBED(voyage-multimodal-3)"]
    pdfs --> ocr["OCR text: AI_PARSE_DOCUMENT (LAYOUT)"]
    vec --> joined["Joined table (VECTOR_MAIN + TEXT + IMAGE_FILEPATH + TITLE)"]
    ocr --> joined
    joined --> css["Cortex Search Service (TEXT + VECTOR indexes)"]
    css --> agent["Cortex Agent (search tool + GET_PAGE_IMAGE_URL UDF)"]
    agent --> cowork["CoWork chat"]
```

Steps:

1. **Bootstrap** an internal, server-side-encrypted, directory-enabled stage.
2. **Upload** source PDFs to `@<stage>/raw_pdf/`.
3. **Paginate** each PDF into per-page PDFs (`paged_pdf/`) and per-page PNGs (`paged_image/`).
4. **Embed images** with `AI_EMBED('voyage-multimodal-3', TO_FILE(...))`.
5. **OCR** each page PDF with `AI_PARSE_DOCUMENT(..., {'mode':'LAYOUT'})`.
6. **Join** vectors + OCR text into one retrieval table (adds a `TITLE` for citations).
7. **Create** a multi-index Cortex Search Service.
8. **Create** the `GET_PAGE_IMAGE_URL` UDF and the Cortex Agent.

## Why both text and vector indexes

The Cortex Search Service is created multi-index:

```sql
TEXT INDEXES TEXT
VECTOR INDEXES VECTOR_MAIN(query_model='voyage-multimodal-3')
```

Each index covers what the other misses:

- **Vector (multimodal image) index** — matches on the visual/semantic content of the page. Captures charts, table layouts, and figures that OCR can distort, and handles paraphrased or conceptual queries.
- **Text (keyword/lexical) index over OCR** — nails exact tokens: ticker symbols, GAAP line-item labels, dates, and precise numbers where lexical match beats embeddings.

Cortex Search runs **hybrid retrieval with semantic reranking**, fusing both signals. Text-only retrieval misses semantically-phrased questions and image-bound tables; vector-only retrieval misses exact-token precision. Together they maximize both recall and precision.

## Displaying the source page image

CoWork renders Cortex Search hits as citation cards, but does not guarantee that a staged PNG is embedded as a full inline image. To reliably surface the page, the agent uses a **per-turn presigned URL**:

1. A custom tool (`GET_PAGE_IMAGE_URL` UDF) calls `GET_PRESIGNED_URL(@<stage>, IMAGE_FILEPATH, <ttl>)` and returns a temporary HTTPS URL.
2. The agent's response instructions tell it to embed that URL as markdown `![page](url)` (and to fall back to a plain link if the client does not render markdown images).

The URL is minted **fresh on every turn**, so it never depends on when the search service last refreshed. Keep the TTL short (this notebook uses 24h); treat URLs as short-lived bearer tokens — do not log them or place them in a public cache. Regenerating is free: call the UDF again. Bytes served over the URL count as egress from the stage's storage.

## Prerequisites

- A Snowflake connection defined in `~/.snowflake/connections.toml`, using a role that can `CREATE DATABASE`, `CREATE CORTEX SEARCH SERVICE`, `CREATE FUNCTION`, and `CREATE AGENT`.
- A warehouse for the search service and UDF (set `WAREHOUSE` in the notebook).
- CoWork (Cortex Agents) enabled on the account.
- Regional availability for `voyage-multimodal-3` and `AI_PARSE_DOCUMENT` (or cross-region inference enabled).

## Local setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install \
    snowflake-snowpark-python \
    "snowflake.core>=1.6.0" \
    pdfplumber pypdf2 \
    pandas matplotlib \
    ipykernel jupyter ipython
python -m ipykernel install --user --name multimodal_rag_agents

export SNOWFLAKE_CONNECTION_NAME=<your-connection-name>
jupyter lab multimodal_rag_agent.ipynb
```

Edit the parameters cell (`DATABASE`, `SCHEMA`, `STAGE`, `WAREHOUSE`, `SERVICE_NAME`, `AGENT_NAME`, `ORCH_MODEL`) to match your environment, then run the cells top to bottom. The notebook is idempotent — re-runs `CREATE OR REPLACE` the tables, service, UDF, and agent.

## Try it in CoWork

1. Open Snowsight - **AI & ML** - **Agents** / **CoWork**.
2. Select your agent (the notebook's display name is *Multimodal RAG (SEC 10-Q)*).
3. Ask a question about your documents — the agent returns a grounded answer, cites the source page, and includes the page image (or its URL).

## Cost analysis

The final notebook section aggregates **credits per pipeline step** and charts them. Each AI step reports credits in an `ACCOUNT_USAGE` view:

| Step | View |
|---|---|
| `AI_EMBED` (image vectors) | `CORTEX_AI_FUNCTIONS_USAGE_HISTORY` |
| `AI_PARSE_DOCUMENT` (OCR) | `CORTEX_AI_FUNCTIONS_USAGE_HISTORY` |
| Cortex Search | `CORTEX_SEARCH_DAILY_USAGE_HISTORY` (by `CONSUMPTION_TYPE`) |
| Agent (SQL/REST) | `CORTEX_AGENT_USAGE_HISTORY` |
| CoWork chat | `SNOWFLAKE_INTELLIGENCE_USAGE_HISTORY` |

Values are in **credits** and are an **approximate estimate based on usage timestamps** — attributed by a time window plus function / service / agent name and the pipeline `QUERY_TAG`, not billing-exact. Note: `ACCOUNT_USAGE` latency varies (minutes to 24h); Cortex Search serving is a continuous per-GB-month charge (not per-run); and CoWork usage is recorded separately from `CORTEX_AGENT_USAGE_HISTORY`. Requires `IMPORTED PRIVILEGES ON DATABASE SNOWFLAKE`.

## Grants (optional, for non-admin consumers)

```sql
GRANT USAGE ON DATABASE <DATABASE> TO ROLE <consumer_role>;
GRANT USAGE ON SCHEMA   <DATABASE>.<SCHEMA> TO ROLE <consumer_role>;
GRANT READ  ON STAGE    <DATABASE>.<SCHEMA>.<STAGE> TO ROLE <consumer_role>;
GRANT USAGE ON CORTEX SEARCH SERVICE <DATABASE>.<SCHEMA>.<SERVICE_NAME> TO ROLE <consumer_role>;
GRANT USAGE ON FUNCTION <DATABASE>.<SCHEMA>.GET_PAGE_IMAGE_URL(STRING) TO ROLE <consumer_role>;
GRANT USAGE ON AGENT <DATABASE>.<SCHEMA>.<AGENT_NAME> TO ROLE <consumer_role>;
```

## Running on Snowflake compute

The notebook runs from a local Jupyter kernel by default, but the two compute-heavy steps — rendering pages to PNG/PDF and calling `AI_EMBED` / `AI_PARSE_DOCUMENT` — benefit from running inside Snowflake.

**Notebooks on Container Runtime (recommended).** Run this notebook as a Workspace notebook on Container Runtime and the kernel executes on an SPCS compute-pool node with that node's full vCPUs/RAM. Use `session = get_active_session()` (no `connections.toml`), install a fast renderer with `!pip install pymupdf` (requires a PyPI external-access integration or the Snowflake PyPI Artifact Repository), and distribute page rendering across the node's cores:

Because the notebook runs inside Snowflake, stage `PUT`/`GET` are intra-Snowflake instead of a round-trip from your laptop. A Container Runtime notebook is a **single node** — plenty for a few hundred pages.

> **Cost note:** Container Runtime and SPCS jobs bill compute-pool credits while active (plus a small warehouse for SQL and rendering output), instead of warehouse-only credits.

### Incremental AI processing (lower recurring cost)

`AI_EMBED` and `AI_PARSE_DOCUMENT` are the most expensive steps, and re-running them on the full corpus re-bills every page. Make them **incremental** — persist results and process only pages that aren't already stored:

