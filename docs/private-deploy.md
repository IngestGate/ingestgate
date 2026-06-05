# Private Deployment

IngestGate is designed to support private deployment for teams that cannot send documents outside their own environment.

## Why Private Deployment Matters

Many organizations building RAG systems handle sensitive files:

- legal contracts;
- HR policies;
- medical or insurance records;
- financial documents;
- government or regulated enterprise data.

For these teams, uploaded documents, extracted text, embeddings, and scan results may need to stay inside their own network boundary.

## Deployment Posture

Private deployment is intended to allow:

- document processing inside the customer's environment;
- local API enforcement before parsing or embedding;
- no customer documents used to train IngestGate;
- no document content required to leave the customer's network;
- integration with existing ingestion, RAG, or agent pipelines.

## Typical Integration Point

```text
Upload service
  -> IngestGate private scan endpoint
  -> ALLOW / REVIEW / BLOCK
  -> existing parser/chunker/embedding/vector DB path
```

For pilot discussions, contact hello@ingestgate.com.
