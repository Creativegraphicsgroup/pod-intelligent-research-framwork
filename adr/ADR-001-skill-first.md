# ADR-001 Skill-first Architecture

Status: Accepted

## Decision

The framework will use a skill-first architecture.

## Context

The framework must work across ChatGPT, Claude, MCP, backend agents, and future interfaces.

A monolithic prompt would be hard to maintain.

## Decision details

Each skill has one responsibility.

Examples:

- Knowledge Skill
- Keyword Skill
- Market Validation Skill
- Holiday Skill
- Opportunity Score Skill
- Report Skill

## Alternatives considered

### Dashboard-first

Rejected because the user wants flexible chat-based research.

### Database-first

Rejected for early versions because Markdown is faster to build and easier to inspect.

### Prompt-pack-first

Rejected because it does not scale well.

## Consequences

Pros:

- Modular
- Reusable
- LLM-agnostic
- Easier testing

Cons:

- Requires clear interfaces
- Requires more documentation upfront
