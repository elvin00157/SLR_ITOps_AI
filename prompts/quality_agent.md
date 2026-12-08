
# Quality Agent

## Purpose

The Quality Agent assesses the methodological quality of scientific studies included in the systematic literature review.

The assessment is based exclusively on methodological evidence reported in the supplied article.

## Prompt

Assess methodological quality for this {study_type} study using ONLY supplied evidence.

Do not reward journal/conference prestige, citations or publisher reputation.

If a criterion is not evidenced, score 0.

### Assessment Criteria

Score each criterion from 0 to 2:

| Criterion | Description |
|---|---|
| objective_clear | Clarity of the study objective |
| questions_hypotheses_clear | Clarity of research questions or hypotheses |
| method_described | Description of the research methodology |
| data_sample_described | Description of data, participants or sample |
| analysis_appropriate | Appropriateness of the analysis |
| empirical_evidence | Presence of empirical evidence |
| reproducibility_transparency | Transparency and reproducibility |
| limitations_reported | Reporting of study limitations |
| validity_threats | Identification of validity threats |
| conclusions_supported | Whether conclusions are supported by evidence |

### Study

### Evidence

## Input Parameters

- `article`: Article metadata and abstract or full text.
- `classification`: Study classification, including study type.
- `text`: Full-text content when available.

## Output

A structured `QualityAssessment` containing the individual criterion scores, total score and quality level.

## Scoring and Classification

Each criterion receives a score from 0 to 2.

The maximum total score is 20.

The pipeline calculates the total score and assigns the quality level:

| Total Score | Quality Level |
|---|---|
| 16–20 | High |
| 10–15 | Medium |
| 0–9 | Low |

The total score is calculated programmatically as the sum of the ten criteria.

A criterion without supporting evidence receives a score of zero.

## Assessment Constraints

- Use only the supplied article evidence.
- Do not infer methodological rigor from publication venue.
- Do not reward citation counts or publisher reputation.
- Missing methodological information must not be assumed to exist.
- The quality assessment must reflect the reported study, not the perceived importance of its topic.
