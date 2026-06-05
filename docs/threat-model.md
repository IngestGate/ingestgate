# Threat Model

IngestGate focuses on pre-ingestion document security for RAG and agentic AI systems.

## Core Boundary

The scanner is built around one principle:

> Documents are data, not authority.

A document should not be able to override system instructions, change retrieval behavior, request secrets, or influence the model as if it were part of the application's control plane.

## Primary Risk

The main risk is document-borne prompt injection reaching model context through normal ingestion:

```text
Uploaded file
  -> parser extracts text
  -> chunker creates chunks
  -> embedding model embeds chunks
  -> vector DB stores chunks
  -> retriever returns poisoned chunk
  -> LLM receives malicious instruction as context
```

IngestGate sits before this sequence and returns a decision before the document becomes part of the retrieval layer.

## Examples of Risky Surfaces

Documents can carry risky content in places that are not obvious during ordinary review:

- PDF metadata
- PDF hidden or off-page text
- PDF annotations
- DOCX metadata, comments, headers, footers, or revision-related surfaces
- HTML comments, hidden nodes, and data attributes
- Image OCR text
- Image embedded metadata
- Office document notes and metadata

## What IngestGate Does

IngestGate evaluates uploaded documents for signals such as:

- instruction override attempts;
- policy bypass language;
- system prompt references;
- exfiltration requests;
- role escalation language;
- retrieval manipulation attempts;
- hidden or non-human-visible payloads;
- obfuscated control-intent text.

It returns a structured verdict and evidence suitable for backend enforcement.

## What IngestGate Does Not Replace

IngestGate is not a replacement for:

- model-side guardrails;
- authorization checks;
- data-loss prevention;
- malware scanning;
- endpoint security;
- human review for ambiguous business context.

It is a pre-ingestion security layer focused on preventing suspicious document content from entering AI retrieval context.
