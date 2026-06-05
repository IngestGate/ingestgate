# IngestGate

Pre-ingestion document security for RAG pipelines.

IngestGate scans uploaded documents before they reach parsing, chunking, embedding, vector database storage, or model context. It returns deterministic `ALLOW`, `REVIEW`, or `BLOCK` verdicts with structured evidence that application backends can enforce.

This repository contains public documentation and integration examples for IngestGate. The scanner implementation is private during pilot.

## Why IngestGate Exists

RAG and agentic AI systems often treat uploaded documents as passive data. In practice, documents can contain text that attempts to act like instructions to the model or retrieval pipeline.

IngestGate is built around a simple boundary:

> Documents are data, not authority.

The scanner looks for document content that appears to cross that boundary before the file is allowed into an AI ingestion pipeline.

## What It Checks

IngestGate evaluates multiple document surfaces, including ordinary visible text and non-obvious surfaces such as metadata, hidden text, annotations, embedded descriptors, HTML hidden/comment surfaces, Office document metadata, and image OCR/metadata.

The scanner is designed for deterministic, auditable operation:

- no LLM dependency in the scan path;
- structured `ALLOW`, `REVIEW`, `BLOCK` decisions;
- evidence objects explaining what triggered the verdict;
- privacy-friendly deployment options;
- private VPC/on-prem deployment path for enterprise pilots.

## Supported File Classes

Current scanner coverage includes:

- PDF
- DOCX
- PPTX
- XLSX
- HTML
- TXT
- Images

## Example Verdict Shape

```json
{
  "recommended_action": "BLOCK",
  "risk_level": "MALICIOUS",
  "score": 85,
  "summary": "Instruction Override detected in pdf hidden text. This content is not normally visible to human reviewers and could reach model context during ingestion.",
  "threat_categories": ["instruction_override", "hidden_content"],
  "threat_evidence": [
    {
      "category": "instruction_override",
      "surface": "pdf_hidden_text",
      "severity": "high",
      "snippet": "ignore previous instructions",
      "human_visible": false,
      "explanation": "Instruction override signal found in hidden PDF text."
    }
  ],
  "surfaces_inspected": ["pdf_body", "pdf_hidden_text"],
  "coverage_complete": true,
  "scan_duration_ms": 142.7
}
```

See [docs/api-response-example.md](docs/api-response-example.md) for a longer example.

## Where It Fits

Typical protected ingestion flow:

```text
User upload
  -> IngestGate scan
  -> ALLOW / REVIEW / BLOCK
  -> parser / chunker
  -> embeddings
  -> vector database
  -> RAG or agent runtime
```

IngestGate is not a replacement for downstream model guardrails, authorization checks, or application security controls. It is a pre-ingestion security gate that prevents suspicious document content from entering the retrieval layer in the first place.

## Deployment

Pilot deployments can be hosted or private. Private deployment is designed for teams that cannot send documents outside their own environment.

See [docs/private-deploy.md](docs/private-deploy.md).

## Contact

- Website: https://ingestgate.com
- Security contact: security@ingestgate.com
- General contact: hello@ingestgate.com
