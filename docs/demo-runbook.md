# Demo Runbook (15 minutes)

## Objective

Demonstrate end-to-end ingestion of unstructured files in watsonx.data integration and enriched indexing in OpenSearch (entities, keywords, embeddings).

## Suggested timing

- 0:00-2:00 Context and challenge
- 2:00-5:00 Show flow design
- 5:00-8:00 Run the flow
- 8:00-13:00 Query in OpenSearch
- 13:00-15:00 Value recap and Q&A

## Presenter script

### 1) Context

"We have unstructured enterprise content that is difficult to discover quickly. This pipeline turns raw files into searchable, enriched chunks."

### 2) Flow walkthrough (watsonx.data integration)

Show the pipeline steps in order:

1. Import files from source.
2. Normalize and chunk content.
3. Extract entities.
4. Extract keywords.
5. Generate embeddings.
6. Write chunk-level records into OpenSearch.

Call out that chunk-level indexing improves retrieval and explainability.

### 3) Run and observe

Start job run and highlight:

- records/documents read
- chunks produced
- run completion state

### 4) Query examples in OpenSearch

Use queries from `opensearch/sample-queries.md`:

- keyword search for policy/support phrase
- entity-based filter (`entities.type`, `entities.name`)
- semantic search with vector field

### 5) Recap

"This approach gives us faster indexing, stronger relevance, and metadata-ready retrieval for downstream RAG and analytics."

## Validation checklist

- [ ] Index exists in OpenSearch
- [ ] Flow completes successfully
- [ ] Chunks include entities/keywords/embedding fields
- [ ] Keyword query returns relevant chunks
- [ ] Semantic query returns conceptually similar chunks
- [ ] Results can be traced to source document and chunk

## Troubleshooting quick notes

- If low-quality entities: adjust chunk size and extraction settings.
- If sparse keyword coverage: validate source text cleanup.
- If semantic relevance is weak: verify embedding model and vector dimensions match index mapping.
