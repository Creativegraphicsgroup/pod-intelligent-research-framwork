# Design Principles

## Question answered by this file

What principles should guide all framework design?

## 1. Skill-first

Each skill should do one job.

Examples:

- Knowledge Skill retrieves knowledge.
- Keyword Skill generates keywords.
- Market Skill validates market signals.
- Report Skill formats the final answer.

## 2. Markdown-first

Markdown is the default knowledge format in early versions.

Reasons:

- Easy to edit
- Easy to review on GitHub
- Easy for LLMs to read
- Easy to migrate later

## 3. LLM-agnostic

The framework should not depend on a specific model.

It should work with:

- ChatGPT
- Claude
- Gemini
- Cursor
- MCP clients
- Backend agents

## 4. Data-source agnostic

No single data provider should be required.

Etsy data may come from:

- Official API
- MCP provider
- Public data provider
- Internal crawler

The framework defines what signals are needed, not which vendor must provide them.

## 5. Knowledge is reusable

A Teacher knowledge package should be reusable across:

- keyword generation
- market validation
- holiday planning
- launch planning
- examples
- tests

## 6. Concepts before keywords

A concept is a commercial combination.

A keyword is a search phrase derived from a concept.

Do not confuse the two.

## 7. Evidence over confidence

A confident answer without evidence is worse than a cautious answer with clear assumptions.

## 8. One file, one responsibility

Each file should answer one main question.

Examples:

- `VISION.md` answers why the framework exists.
- `TERMINOLOGY.md` defines vocabulary.
- `SYSTEM_BOUNDARY.md` defines what is in scope and out of scope.

## 9. Composable architecture

Every layer should be replaceable:

- Knowledge layer
- Skill layer
- Market connectors
- Planner
- Report layer

## 10. Human-in-the-loop

The framework supports human decision-making.

It does not replace creative judgment, brand strategy, or legal review.
