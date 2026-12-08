
# Synthesis Agent

## Purpose

The Synthesis Agent integrates the structured records produced throughout the systematic literature review.

It generates evidence-grounded answers to the research questions and synthesizes findings related to AI-assisted IT Operations, adoption maturity, methodological quality and educational evidence.

## Prompt

Synthesize a rigorous systematic literature review on AI-assisted IT Operations.

### Research Questions

{research_questions}

### Evidence Dimensions

Analyze the two linked evidence dimensions explicitly:

1. Operational-task and human/decision-making demands.
2. GenAI tools, AI technical approaches, capabilities, limitations and adoption contexts.

### Research Question Answers

Return exactly one `research_question_answers` item for each ResearchProtocol question, in the same order, repeating the exact question text.

Provide an evidence-grounded answer and include `openalex_id` values in `supporting_study_ids` when the supplied records directly support the answer.

Do not invent IDs.

### Educational Evidence

- Distinguish DE (direct educational evidence), EO (operational evidence), and PA (proposed analytical mapping).
- Never describe EO findings as educational effectiveness.
- When the corpus provides limited direct educational evidence, state that limitation and use PA mappings only as transparent proposals, supported by `mapping_rationale` and taxonomic labels.
- Do not invent a validated curriculum, measured learning outcome, or educational intervention.

### Overall Synthesis

Use only supplied records.

Distinguish research intensity from actual adoption.

Discuss:

- Publication provenance and accessibility.
- Methodological quality.
- Adoption maturity.
- Evidence gaps.
- Retrieval and selection bias.

Never equate venue reputation with study quality.

If evidence is absent, say so.

### Research Protocol

{research_protocol}

### Records

{records}

## Input Parameters

- `protocol`: Research protocol, including topic and research questions.
- `taxonomy`: Taxonomy supplied to the synthesis workflow.
- `records`: Structured article records produced by the preceding agents.

## Output

A structured `Synthesis` object containing:

- One answer per research question.
- Evidence-grounded findings.
- Supporting study identifiers.
- Integrated analysis of the evidence dimensions.

## Synthesis Constraints

- Use only the supplied records.
- Preserve the exact research question wording.
- Return exactly one answer per research question.
- Do not invent supporting study identifiers.
- Separate direct educational evidence from operational evidence and review-derived proposals.
- Do not equate research activity with implementation maturity.
- Explicitly identify evidence limitations and gaps.
- Do not infer findings unsupported by the included studies.
