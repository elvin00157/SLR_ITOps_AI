# SLR Orchestrator – Agent Prompts

This directory contains the prompts used by the AI agents responsible for supporting the systematic literature review (SLR) workflow on **AI-assisted IT Operations**.

The orchestrator uses specialized agents to perform literature retrieval, study screening, disagreement resolution, evidence extraction, methodological quality assessment, AI adoption maturity assessment, and evidence synthesis.

Each agent has a specific responsibility and produces structured outputs that are consumed by subsequent stages of the workflow.

## 1. Agent Architecture

The system is organized into six specialized agents:

| Agent | Main Responsibility | Output |
|---|---|---|
| Screening Agent | Study eligibility assessment | `ScreeningBatch` |
| Adjudicator Agent | Resolution of disagreements between reviewers | `AdjudicationBatch` |
| Metadata Agent | Structured evidence extraction and classification | `Classification` |
| Quality Agent | Methodological quality assessment | `QualityAssessment` |
| Adoption Agent | AI adoption maturity assessment | `AdoptionAssessment` |
| Synthesis Agent | Integrated evidence synthesis and research question answering | `Synthesis` |

The agents use structured LLM responses to facilitate data validation, storage, and subsequent analysis.

## 2. Workflow Overview

The conceptual workflow consists of the following stages:

1. **Literature retrieval:**  Executes the literature retrieval strategy using OpenAlex.
2. **Study screening:** The Screening Agent evaluates articles against the predefined inclusion and exclusion criteria. Screening can be performed independently by multiple reviewers and at different stages (abstract and full-text screening).
3. **Disagreement resolution:** The Adjudicator Agent evaluates conflicting reviewer decisions and provides an evidence-based resolution.
4. **Evidence extraction:** The Metadata Agent extracts operational, technological, and educational information from the selected studies.
5. **Methodological quality assessment:** The Quality Agent evaluates the methodological quality of each study using a predefined assessment rubric.
6. **AI adoption assessment:** The Adoption Agent classifies the maturity of AI adoption based on explicit evidence reported in the studies.
7. **Evidence synthesis:** The Synthesis Agent integrates the structured records and generates evidence-grounded answers to the research questions.

The workflow is designed to combine automated processing with human supervision and validation.

## 3. Agent Descriptions

### 3.1 Screening Agent

**File:** `screening_agent.md`

The Screening Agent evaluates studies against the eligibility criteria defined in the research protocol.

It supports:

- Abstract screening.
- Full-text screening.
- Independent reviewer decisions.
- Evidence-based eligibility assessment.

A key design consideration is the preservation of article identity and ordering.

OpenAlex identifiers are treated as authoritative system-generated identifiers. The LLM is not trusted to reproduce them. Instead, the pipeline restores the original identifiers using the positional correspondence between submitted articles and returned decisions.

The implementation also validates that exactly one decision is returned for each submitted article.

### 3.2 Adjudicator Agent

**File:** `adjudicator_agent.md`

The Adjudicator Agent resolves disagreements between independent reviewers.

It receives the original article metadata and both reviewer decisions. Its purpose is to evaluate the conflicting assessments rather than automatically selecting one reviewer.

The agent must explain the rule applied to reach the final adjudication.

### 3.3 Metadata Agent

**File:** `metadata_agent.md`

The Metadata Agent performs structured evidence extraction from article metadata, abstracts, and available full-text content.

It classifies and extracts information related to:

- Study design.
- AI technologies and techniques.
- IT Operations skill, tasks and roles.
- Operational use cases.
- Educational contexts and evidence.
- Competencies and learning outcomes.
- Assessment methods and reported educational results.
- Anderson–Krathwohl cognitive process levels.

A central methodological principle is the separation of source-reported findings from analytical mappings proposed by the review.

Three evidence categories are used:

| Code | Evidence Type | Description |
|---|---|---|
| DE | Direct Educational Evidence | Educational findings explicitly reported by the source. |
| EO | Operational Evidence | Operational findings related to AI tools, tasks, capabilities, limitations, or deployment. |
| PA | Proposed Analytical Mapping | Educational interpretations or mappings proposed by the review rather than reported by the source. |

The agent uses canonical taxonomy labels and applies post-processing validation to prevent unsupported or non-canonical classifications.

### 3.4 Quality Agent

**File:** `quality_agent.md`

The Quality Agent assesses methodological quality using ten predefined criteria.

Each criterion receives a score between 0 and 2, resulting in a maximum score of 20.

The assessment criteria cover:

- Clarity of objectives.
- Research questions or hypotheses.
- Methodological description.
- Data and sample description.
- Appropriateness of analysis.
- Empirical evidence.
- Reproducibility and transparency.
- Reported limitations.
- Validity threats.
- Support for conclusions.

The resulting quality levels are:

| Score | Quality Level |
|---|---|
| 16–20 | High |
| 10–15 | Medium |
| 0–9 | Low |

The scoring rubric is applied consistently across studies. Publication venue, publisher reputation, and citation counts are not considered quality indicators.

### 3.5 Adoption Agent

**File:** `adoption_agent.md`

The Adoption Agent assesses the maturity of AI adoption based exclusively on explicit evidence reported in the studies.

It uses seven adoption levels:

1. Conceptual.
2. Experimental.
3. Proof of Concept.
4. Pilot.
5. Production.
6. Organizational adoption.
7. Unknown.

Production classification requires explicit evidence of operational deployment. Organizational adoption requires evidence of sustained organizational integration, governance, or operational metrics.

The agent also provides an evidence score (0–10) and supporting quotations when available.

### 3.6 Synthesis Agent

**File:** `synthesis_agent.md`

The Synthesis Agent integrates the structured evidence extracted throughout the review.

Its responsibilities include:

- Answering each research question using the supplied evidence.
- Identifying supporting studies through their OpenAlex identifiers.
- Integrating operational, technological, and educational findings.
- Discussing methodological quality and adoption maturity.
- Identifying evidence gaps and potential retrieval or selection biases.
- Distinguishing research activity from actual implementation and adoption.

The agent must preserve the distinction between direct educational evidence, operational evidence, and review-derived analytical proposals.

It must also report limitations when the available evidence does not support a conclusion.

## 4. Design Principles

The prompts follow several methodological and technical principles:

**Evidence-grounded extraction:** Agents must rely exclusively on the supplied article metadata and source text. Unsupported information must not be invented.

**Separation of evidence and interpretation:** Source-reported findings must remain distinguishable from analytical interpretations proposed by the review.

**Structured outputs:** Agents return predefined structured response models to facilitate validation, persistence, and downstream analysis.

**Reproducibility:** Fixed retrieval queries and predefined assessment criteria support consistency across executions.

**Human supervision:** Automated decisions and extracted classifications remain subject to human inspection and validation.

## 5. Directory Structure

```text
prompts/
├── README.md
├── search_agent.md
├── screening_agent.md
├── adjudicator_agent.md
├── metadata_agent.md
├── quality_agent.md
├── adoption_agent.md
└── synthesis_agent.md
```

## 6. Reproducibility and Versioning

Changes to prompts may affect retrieval, screening decisions, evidence extraction, classification, and synthesis.

It is important to mention that given the nature of language models, their reproducibility cannot be guaranteed with accuracy.