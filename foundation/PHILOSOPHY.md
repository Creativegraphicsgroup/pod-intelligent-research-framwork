# Philosophy

## Question answered by this file

What does the project believe?

## Core philosophy

> Knowledge before Data. Data before AI.

This is the central philosophy of the framework.

### Knowledge before Data

Market data is noisy.

A keyword may have volume but weak buyer intent. A product may appear trendy but lack seasonal fit. A listing may rank well because of shop strength rather than niche strength.

Structured knowledge helps the system understand what is commercially meaningful before collecting data.

### Data before AI

AI should not invent demand, sales, or competition.

AI should reason over evidence.

If evidence is unavailable, AI should produce a hypothesis and mark it as unvalidated.

### Reasoning before Prompting

The framework should not depend on one giant prompt.

It should separate:

- Knowledge
- Rules
- Skills
- Market validation
- Reporting

### Validation before Recommendation

A recommendation should come after validation.

If validation is weak, the output should say:

- monitor
- validate further
- low confidence
- insufficient data

### Composition before Keywords

The framework should compose commercial concepts first.

Example:

```text
Teacher + First Grade + Halloween + Funny + Shirt
```

Then generate keywords.

This is better than starting from random keyword expansion.

### Specification before Code

Architecture decisions should be written before implementation.

This prevents the project from becoming a messy collection of prompts, scripts, and connectors.

## Practical belief

POD research is not only search volume.

It is the intersection of:

- persona identity
- buyer motivation
- occasion timing
- emotional trigger
- product fit
- market demand
- competition
- design feasibility
