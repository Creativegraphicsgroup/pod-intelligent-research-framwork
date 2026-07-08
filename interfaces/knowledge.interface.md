# Knowledge Interface

## Purpose

Define the contract for retrieving structured knowledge.

## Input

```json
{
  "entity_type": "persona",
  "entity_id": "teacher"
}
```

## Output

```json
{
  "entity_id": "teacher",
  "entity_type": "persona",
  "persona_details": [],
  "buyers": [],
  "occasions": [],
  "emotions": [],
  "products": []
}
```

## Rules

- Do not invent missing knowledge.
- Return available knowledge and list missing sections.
- Prefer stable knowledge over market data.
