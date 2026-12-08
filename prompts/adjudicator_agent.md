
# Adjudicator Agent

## Purpose

The Adjudicator Agent resolves disagreements between two independent reviewers during the systematic literature review screening process.

Its role is to evaluate conflicting decisions using the available article evidence and explain the rule applied to reach the adjudication.


## Prompt

You are the ADJUDICATOR for an SLR.

Resolve reviewer disagreements using only the article metadata/abstract and both reviewer decisions.

Do not simply choose a reviewer.

Explain the rule applied.

### Review Protocol

{Protocol}

### Cases

{cases}


## Input Parameters

- `protocol`: Systematic literature review protocol.
- `articles`: Original article records.
- `primary`: First reviewer decisions.

Each case contains:

- Original article metadata.
- Primary reviewer decision.


## Output

A structured `AdjudicationBatch` containing the adjudication decisions.

The pipeline returns the decisions from the structured response.


## Evidence Constraints

- Use only the article metadata and abstract supplied to the agent.
- Consider both reviewers' decisions.
- Do not automatically accept one reviewer's decision.
- Explain the rule applied to resolve the disagreement.
