
# Adoption Agent

## Purpose

The Adoption Agent assesses the maturity of AI adoption reported in scientific studies.

It identifies the level of implementation based exclusively on explicit evidence in the article.

## Prompt

Assess AI adoption maturity from explicit evidence only.

### Adoption Levels

Use the following levels:

1. Conceptual
2. Experimental
3. Proof of Concept
4. Pilot
5. Production
6. Organizational adoption
7. Unknown

### Classification Rules

- Conceptual claims are not adoption.
- Production requires explicit operational deployment.
- Organizational adoption requires sustained organizational integration, governance or operational metrics.

### Evidence Assessment

Give `evidence_score` from 0 to 10 and exact short quotes when available.

Missing evidence must not be inferred.

### Article

{Article_title}

### Evidence

{source}

## Input Parameters

- `article`: Article metadata and title.
- `text`: Full-text content when available; otherwise the abstract.

## Output

A structured `AdoptionAssessment` containing:

- Adoption maturity level.
- Evidence score (0–10).
- Exact short supporting quotations when available.

## Evidence Constraints

- Adoption maturity must be supported by explicit evidence.
- Conceptual discussion alone does not demonstrate implementation.
- Experimental validation must not be classified as production.
- Production requires evidence of operational deployment.
- Organizational adoption requires evidence of sustained organizational integration, governance or operational metrics.
- Missing information must not be interpreted as evidence of adoption.

## Implementation Notes

The source text is truncated according to `max_fulltext_chars_for_llm` (default=20000) before being submitted to the model.

The structured assessment is returned directly by the LLM.
