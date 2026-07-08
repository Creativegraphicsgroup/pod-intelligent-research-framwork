# Market Interface

## Purpose

Define how external market signals should be represented.

## Standard market signal

```json
{
  "keyword": "teacher halloween shirt",
  "source": "etsy",
  "date": "2026-07-08",
  "metric": "competition",
  "value": 2800,
  "confidence": "medium"
}
```

## Supported source categories

- google
- etsy
- amazon
- pinterest
- tiktok
- reddit
- internal

## Rules

- Source must be named.
- Date must be included.
- Confidence must be included.
- Unknown values must be null, not invented.
