---
name: "issue"
description: "Use when drafting a bug issue for a repository, including the final report of locate-system-problem: write a thin, clean issue with a [TYPE][Component] title, matching the example's structure, pinned permalinks, repro, and control."
---

# Bug issue

Write the issue to `ISSUE.md`, with the title on the first line. Match the example below exactly: same headings, same order, same length and tone. Keep it thin, with no extra sections, no background, and no filler.

## Title

Format: `[TYPE][Component] <trigger> <symptom>`

- `TYPE`: `BUG`, `DOCS`, `FEATURE`, `PERF`, `QUESTION`. Use `BUG` for this skill.
- `Component`: the part of the project that fails, named the way the repo names it (`Ingestion`, `Retriever`, `Milvus`, `API`, `Helm`). Add a second tag only if the bug crosses two components: `[BUG][Ingestion][NV-Ingest]`.
- Body: say what triggers the bug and what goes wrong, in under 90 characters. Put identifiers in backticks. Don't say "broken", "doesn't work", or "issue with".
- If the repo's form adds its own prefix (e.g. `[BUG]:`), keep that prefix and still add the component tag.

Good: `[BUG][Ingestion] Custom metadata field `source` passes validation but fails with IndexError`
Bad: `Bug with metadata upload`

## Rules

- Pin the version. Link code as `/blob/<tag-or-commit-SHA>/<path>#Lx-Ly`, never `main`.
- Repro starts from a clean clone of the tag, uses the smallest input, and is copy-pasteable.
- Include a control that changes exactly one variable and passes.
- Quote errors, status codes, and response bodies verbatim.
- Write "Likely cause" unless the cause is confirmed.
- Env tables list only components on the failing path.
- Never include secret values, only env var names.
- Only tick boxes for things actually done.
- If the repo has its own issue template, keep its headings and order, and apply these rules to the content.
- When the cause passes through more than one step or component (always the case after a deep investigation), add one Mermaid `flowchart` under the cause heading. Label each edge `Proven` or `Hypothesis`. A single-step cause gets no diagram. Everything else in the issue stays the same.

## Example

````markdown
[BUG][Ingestion] Custom metadata field `source` passes validation but fails with IndexError

### Version

RAG Blueprint v2.6.2

### Describe the bug.

Custom `source=example` passes validation (HTTP 200), then fails ingestion with `IndexError: single positional indexer is out-of-bounds`. Expected: successful ingestion or a clear validation error. The blocking upload also returns HTTP 200 with zero completed documents and an empty `failed_documents` list.

[NVIDIA's metadata docs](https://docs.nvidia.com/rag/latest/custom-metadata.html#system-managed-metadata-fields) reserve `type`, `subtype`, and `location`, but omit the conflicting `source` field.

#### Likely cause

RAG's [CSV builder](https://github.com/NVIDIA-AI-Blueprints/rag/blob/v2.6.2/src/nvidia_rag/utils/common.py#L312-L359) overwrites its `source=<file path>` join column with custom metadata. NV-Ingest's [metadata join](https://github.com/NVIDIA/NeMo-Retriever/blob/26.3.0/client/src/nv_ingest_client/util/vdb/milvus.py#L691-L700) then indexes an empty match with `.iloc[0]`.

#### Proposed fix

- Document and reject conflicting field names, including `source`, or separate internal join keys from custom fields.
- Handle empty metadata matches with a clear error.

### Minimum reproducible example
With `NGC_API_KEY` set and [NVIDIA's Docker prerequisites](https://docs.nvidia.com/rag/2.6.0/deploy-docker-nvidia-hosted.html#prerequisites) installed, clone and start the Milvus-backed ingestion stack:

```bash
git clone --depth 1 --branch v2.6.2 https://github.com/NVIDIA-AI-Blueprints/rag.git rag-repro
cd rag-repro
source deploy/compose/.env
source deploy/compose/nvdev.env
export APP_VECTORSTORE_NAME=milvus
export APP_VECTORSTORE_URL=http://milvus:19530
docker compose --profile milvus \
  -f deploy/compose/vectordb.yaml \
  -f deploy/compose/docker-compose-ingestor-server.yaml \
  up -d
```

Once `/v1/health?check_dependencies=true` reports the ingestion dependencies ready, create the collection and send a blocking upload:

```bash
curl -sS http://localhost:8082/v1/collection \
  -H 'Content-Type: application/json' \
  -d '{
    "collection_name": "source_collision_repro",
    "metadata_schema": [{"name": "source", "type": "string"}]
  }'

printf 'Metadata test\n' > repro.md
curl -sS http://localhost:8082/v1/documents \
  -F 'documents=@repro.md' \
  -F 'data={
    "collection_name": "source_collision_repro",
    "blocking": true,
    "generate_summary": false,
    "custom_metadata": [{"filename": "repro.md", "metadata": {"source": "example"}}]
  }'
```
Control: use `origin_source` in both requests and a different collection name. The requests were executed on a running stack. Startup configuration was validated against the cloned tag.

### Relevant log output
#### Test

| Metadata | Create/upload HTTP | State | Completed documents |
| --- | --- | --- | --- |
| `source=example` | 200/200 | `FAILED` | 0 |
| `origin_source=example` | 200/200 | `FINISHED` | 1 |

Actual blocking-upload response: **HTTP 200 OK**, with this body (formatted):
```bash
{
  "message": "Failed to upload documents due to error: single positional indexer is out-of-bounds",
  "total_documents": 1,
  "documents_completed": 0,
  "batches_completed": 0,
  "documents": [],
  "failed_documents": [],
  "validation_errors": []
}
```

### Full env printout
Summary:

| Setting | Value |
| --- | --- |
| Container OS / host kernel | Ubuntu 22.04.5 LTS / Linux 6.8.0-124-generic (x86_64) |
| CPU | Intel Core i7-9700F, 8 cores |
| Docker / Compose | 29.7.2 / 5.5.0 |
| RAG Blueprint | v2.6.2 |

| Setting | RAG ingestor | NV-Ingest worker |
| --- | --- | --- |
| Image tag | `ingestor-server:2.6.0` | `nv-ingest:26.3.0` |
| Python | 3.13.13 | 3.12.13 |
| `nv-ingest-client` | 26.3.0 | 2026.3.16.dev20260316 |
| `pandas` | 2.3.3 | 3.0.1 |
| `pymilvus` | 2.6.9 | 2.6.10 |
| Memory limit | 3 GiB | 16 GiB |
| Shared memory | 2 GiB | 5 GiB |

### Other/Misc.

_No response_

### Code of Conduct

- [x] I agree to follow __THIS PROJECT__'s Code of Conduct
- [x] I have searched the [open bugs](https://github.com/NVIDIA-AI-Blueprints/rag/issues?q=is%3Aopen+is%3Aissue+label%3Abug) and have found no duplicates for this bug report
````
