# ADR-002 Markdown-first Knowledge

Status: Accepted

## Decision

The framework will use Markdown as the first knowledge storage format.

## Rationale

Markdown is:

- Human-readable
- GitHub-friendly
- Easy for LLMs to parse
- Easy to version
- Easy to migrate to database later

## Alternatives considered

### Supabase first

Good for dynamic market data, but heavy for early knowledge modeling.

### Neo4j first

Too much complexity for v0.

### JSON only

Useful for validation, but less readable for humans.

## Consequences

Markdown will store stable knowledge.

Dynamic market data may later live in Supabase or another database.
