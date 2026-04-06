# Beginner Guide: watsonx.data integration flow to OpenSearch

This guide explains how to build an unstructured data flow in watsonx.data integration and load the results into OpenSearch.

It is written for beginners and follows the exact order shown in the screenshots from this repo.

## Why this combination helps

### Why use watsonx.data Unstructured Data Integration

- IBM documents unstructured flows that support metadata import, document transformation, entity extraction, and embedding generation for downstream AI/search use cases.
- The platform provides unstructured data curation and unstructured data integration flows as first-class project assets, which helps standardize implementation across teams.
- IBM positions watsonx.data integration as a unified control plane supporting multiple integration styles, which reduces tool sprawl in enterprise data programs .
- The documented model- and service-level prerequisites provide a governed baseline for production-oriented rollout and change control .

### Why use watsonx.data OpenSearch

- OpenSearch supports vector search through Jvector and also supports standard lexical query DSL, enabling combined retrieval patterns in one platform .
- OpenSearch documents vector filtering patterns (efficient filtering, post-filtering, and bool query combinations), which is critical for enterprise retrieval constraints.
- A single index design can store text, metadata, and vector fields, enabling chunk-level retrieval with structured filters and scoring controls.
- OpenSearch Dashboards tooling (including Dev Tools/Query Workbench usage patterns in this guide) supports operational validation and troubleshooting during ingestion and query tuning.

## What this flow does

- Reads documents from an existing S3-compatible connection.
- Extracts text from files.
- Chunks text for retrieval.
- Generates embeddings.
- Writes output to an OpenSearch index.
- Validates output in OpenSearch Query Workbench.

## Before Step 1: Create required connections

Create these two connections first in your watsonx project:

1. Source connection (IBM Cloud Object Storage or S3-compatible storage)
2. Target connection (OpenSearch IBM Cloud)

You can create them from project **Assets -> New asset -> Connect to a data source**.

### A) Create IBM Cloud Object Storage / S3 source connection

Choose **IBM Cloud Object Storage** (or your S3-compatible connector type), then fill:

- connection name
- bucket name
- endpoint/login URL (must match bucket region)
- authentication details (API key or access key/secret key)

If the test fails with 403:

- verify endpoint region matches the bucket region,
- verify credentials belong to the same storage instance as the bucket,
- verify the key has read access.

### B) Create OpenSearch target connection (IBM Cloud version)

In connector selection, choose **OpenSearch IBM Cloud** (not the generic OpenSearch connector).

![Choose OpenSearch IBM Cloud connector](docs/images/00-opensearch-connector-choice.png)

Then fill:

- Name (for example `opensearch`)
- URL
- Username
- Password

Notes:

- Use full URL including `https://`.
- Certificate field is optional in this setup. You can leave it empty.
- Click **Test connection** and confirm success before clicking **Create**.

![OpenSearch IBM Cloud connection form](docs/images/00-opensearch-connection-form.png)

After both connections are created and tested, continue with the flow steps below.

---

## Step 1: Create an unstructured data flow

From the project home page,click **New Asset** then click **Create an unstructured data flow**.

![Create an unstructured data flow](docs/images/01-create-flow-entry.png)

---

## Step 2: Define flow details

In the create screen:

- set a flow name (for example `demo_udi`),
- add a short description,
- confirm the runtime/configuration option,
- click **Create**.

![Define flow details](docs/images/02-flow-config-screen.png)

---

## Step 3: Confirm the canvas opens

After creation, the blank canvas appears. This is where you add nodes in order.

![Blank flow canvas](docs/images/03-empty-canvas.png)

---

## Step 4: Choose source connection and documents

Open the **Connections** node and select your source files from your S3/IBM COS connection.

For the first run, select at least one document (PDF/TXT/DOCX) and click **Select**.

![Select source documents](docs/images/04-select-source-documents.png)

---

## Step 5: Add Extract node

Add the **Extract** (Data extract) node after **Connections**.

This step turns selected files into extracted text that can be chunked and embedded.

![Connections and Extract nodes](docs/images/05-add-connections-and-extract.png)

---

## Step 6: Add Chunking node

Add **Chunking** under Transform data.

Chunking breaks document text into smaller pieces for better retrieval quality.

![Add Chunking node](docs/images/06-add-chunking.png)

---

## Step 7: Add Embeddings node

Add **Embeddings** under Transform data so the flow can generate vectors from chunked text.

At this stage, your flow should show:

`Connections -> Extract -> Chunking -> Embeddings`

![Add Embeddings node](docs/images/07-add-embeddings.png)

---

## Step 8: Select OpenSearch connection for embedding load

When prompted with **Load embeddings**, select your existing OpenSearch connection and continue.

![Select OpenSearch connection](docs/images/08-select-opensearch-connection.png)

---

## Step 9: Configure Embeddings model and add OpenSearch output

Open the **Embeddings** node and choose the embedding model. Then add the **OpenSearch** output node if not already added.

In this screen, you can verify the full flow:

`Connections -> Extract -> Chunking -> Embeddings -> OpenSearch`

Important:

- Keep model dimension consistent with your OpenSearch vector field.
- Example: if your index expects `384`, use a `384` embedding model.

![Configure Embeddings model](docs/images/09-configure-embeddings-model.png)

---

## Step 10: Open OpenSearch node configuration

In the **OpenSearch** node, confirm:

- selected OpenSearch connection,
- index selection mode (existing index or create new),
- mapping action is available.

![OpenSearch node configuration panel](docs/images/10-opensearch-step-config.png)

---

## Step 11: Add feature mappings

The table shows default mappings suggested by the OpenSearch output step.

In the next step, click **Add feature mappings** to add fields explicitly when needed.

Typical/default mappings:

- document id -> `document_id`
- document name -> `document_name`
- text/content -> `content`
- vector embedding -> `vector_embedding`

![Feature mappings table](docs/images/11-add-feature-mappings.png)

---

## Step 12: Map content field explicitly

In the mapping dialog, set `Feature` and `Column` carefully.

For text search and retrieval, make sure the main text column is mapped (for example `content -> content`).

![Content field mapping dialog](docs/images/12-map-content-field.png)

---

## Step 13: Review final flow before run

Before running, verify all nodes are present and configured.

Expected graph:

`Connections -> Extract -> Chunking -> Embeddings -> OpenSearch`

![Completed flow design](docs/images/13-complete-flow-view.png)

---

## Step 14: Run flow and inspect OpenSearch node logs

Click **Run flow**.

Open the OpenSearch node log details and confirm:

- no failed documents,
- expected schema appears,
- records are written.

![OpenSearch node log details](docs/images/14-opensearch-node-log.png)

---

## Step 15: Validate run summary

In run results, check:

- all nodes are complete,
- failed count is zero,
- processed document count is expected.

![Flow run summary](docs/images/15-run-summary.png)

---

## Step 16: Validate data in OpenSearch Query Workbench

Run a SQL/PPL query against your target index to confirm indexed documents are available.

![OpenSearch query result verification](docs/images/16-opensearch-query-results.png)

---

## Step 17: Check indexed document shape in Dev Tools

Open OpenSearch **Dev Tools** and run a search query (for example, `GET your_index/_search`) to inspect the stored document fields.

This helps beginners verify that fields like document id, name, content, and embeddings were written correctly.

![Indexed data in OpenSearch Dev Tools](docs/images/17-dev-tools-data-view.gif)

---

## Quick troubleshooting for beginners

- **403 / access denied on source:** recheck S3 endpoint, region, and key permissions.
- **OpenSearch write fails:** verify index name, credentials, and TLS settings in connection.
- **Embedding mismatch error:** model dimension must match OpenSearch vector field dimension.
- **No rows returned in OpenSearch:** confirm run completed and mappings include content/id fields.

---

## Suggested next improvements

- Add entity extraction/keyword extraction nodes if needed for richer demo outcomes.
- Add a saved query set in OpenSearch for demo day.
- Create a scheduled job once manual run is validated.
