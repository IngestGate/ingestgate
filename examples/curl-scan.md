# Curl Scan Example

```bash
export INGESTGATE_API_KEY="your-api-key"

curl -X POST https://api.ingestgate.com/api/v1/scan \
  -H "X-API-Key: $INGESTGATE_API_KEY" \
  -F "file=@sample.pdf"
```

Recommended backend behavior:

```text
ALLOW  -> continue ingestion
REVIEW -> quarantine or route to manual review
BLOCK  -> stop before parsing, embedding, or vector storage
```

Example shell enforcement:

```bash
VERDICT=$(curl -s -X POST https://api.ingestgate.com/api/v1/scan \
  -H "X-API-Key: $INGESTGATE_API_KEY" \
  -F "file=@sample.pdf")

echo "$VERDICT"
```

Do not place API keys in source control. Use environment variables or your platform's secret manager.
