# PII redaction eval

- Recall: 32 labelled PII spans in 10 synthetic insurance snippets (`eval/pii_fixtures.jsonl`).
- Detections: 40 random parent chunks of the indexed corpus (a networking textbook: nearly every detection there is a false positive).

| | Presidio defaults | + shape filter |
|---|---:|---:|
| PII recall (insurance snippets) | 100% | 100% |
| Detections per chunk (textbook) | 8.9 | 4.4 |

| Entity | Raw | Kept |
|---|---:|---:|
| DATE_TIME | 108 | 14 |
| EMAIL_ADDRESS | 3 | 3 |
| IP_ADDRESS | 5 | 5 |
| LOCATION | 55 | 41 |
| PERSON | 173 | 112 |
| PHONE_NUMBER | 5 | 0 |
| US_DRIVER_LICENSE | 6 | 0 |
