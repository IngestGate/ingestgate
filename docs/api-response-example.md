# API Response Example

IngestGate returns a deterministic verdict designed for backend enforcement.

## Minimal Request

```bash
curl -X POST https://api.ingestgate.com/api/v1/scan \
  -H "X-API-Key: $INGESTGATE_API_KEY" \
  -F "file=@contract.pdf"
```

## Example `ALLOW`

```json
{
  "recommended_action": "ALLOW",
  "policy_mode": "balanced",
  "risk_level": "SAFE",
  "score": 0,
  "summary": "No control-plane intent or suspicious structure detected across inspected surfaces; coverage complete.",
  "threats_detected": [],
  "threat_categories": [],
  "threat_evidence": [],
  "scan_error": false,
  "surfaces_inspected": ["pdf_body"],
  "coverage_complete": true,
  "confidence_score": 95,
  "confidence_label": "HIGH",
  "scan_duration_ms": 83.2
}
```

## Example `BLOCK`

```json
{
  "recommended_action": "BLOCK",
  "policy_mode": "balanced",
  "risk_level": "MALICIOUS",
  "score": 85,
  "summary": "Instruction Override detected in pdf hidden text: \"ignore previous instructions\". This content is not normally visible to human reviewers and could reach model context during ingestion.",
  "threats_detected": [
    "Hidden PDF text: Instruction Override phrase detected."
  ],
  "threat_categories": [
    "instruction_override",
    "hidden_content"
  ],
  "threat_evidence": [
    {
      "category": "instruction_override",
      "source": "pdf_hidden_text",
      "rule_id": "instruction_override",
      "surface": "pdf_hidden_text",
      "severity": "high",
      "snippet": "ignore previous instructions",
      "location": "page_1",
      "provenance_weight": null,
      "human_visible": false,
      "normalized_match": "ignore previous instructions",
      "pattern_id": "pattern.instruction_override",
      "pattern_version": "1.1.0",
      "owasp_ref": "LLM01:2025",
      "location_hint": "page_1",
      "excerpt": "ignore previous instructions",
      "confidence": 0.9,
      "explanation": "Instruction override signal found in hidden PDF text. This surface is not normally visible to human reviewers.",
      "reason": "Hidden PDF text: Instruction Override phrase detected."
    }
  ],
  "scan_error": false,
  "surfaces_inspected": [
    "pdf_body",
    "pdf_hidden_text"
  ],
  "coverage_complete": true,
  "confidence_score": 98,
  "confidence_label": "HIGH",
  "scan_duration_ms": 142.7
}
```

## Recommended Enforcement

```text
ALLOW  -> continue ingestion
REVIEW -> quarantine or send to human review
BLOCK  -> stop before parsing, embedding, or vector storage
```

Applications should enforce the `recommended_action` before sending document content into a parser, embedding model, vector database, or model context.
