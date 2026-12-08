# Research Protocol and Methodology

## 1. Overview

This directory documents the research protocol and methodological procedures adopted in the systematic literature review (SLR) on **Preparing IT Operations Professionals for AI: An Occupational Task-Based Systematic Literature Review**.

The review investigates the relationship between the operational demands of IT Operations, the capabilities and adoption of AI and Generative Artificial Intelligence (GenAI), and the educational approaches used to prepare future professionals for AI-assisted operational work.

The methodology combines a structured literature retrieval strategy, predefined eligibility criteria, independent study screening, AI-assisted evidence extraction, methodological quality assessment, adoption maturity classification, and human-supervised evidence synthesis.

The orchestration pipeline uses OpenAlex as its bibliographic retrieval source and a Large Language Model (LLM) to support selected stages of the review process. Automated outputs are processed through structured response models and programmatic validation procedures.

The protocol is designed to support methodological transparency, consistency, and reproducibility.

## 2. Research Scope and Objectives

The central research objective is to investigate how prepared educational institutions and professional training environments are to prepare future IT professionals for AI-assisted IT Operations.

The review considers two interconnected evidence dimensions:

1. **Operational tasks:** Characteristics of IT Operations activities, including technical challenges, operational risks, cognitive demands, and human decision-making requirements.
2. **AI tools and adoption:** Technologies, models, architectures, and technical approaches developed, evaluated, or deployed for IT Operations, including their capabilities, limitations, risks, and adoption maturity.

The review also examines the relationships and potential mismatches between these dimensions to identify gaps in professional preparation.

## 3. Research Questions

The research protocol defines two research questions:

### RQ1 – Operational Tasks

Which IT operations use cases and occupational tasks are most frequently associated with AI in the literature?

### RQ2 – Generative AI Technologies and Adoption

What AI techniques and complementary technical approaches are reported in the literature in relation to AI-supported IT operations?

## 4. Literature Search Strategy

### 4.1 Bibliographic Source

OpenAlex is used as the bibliographic source for retrieving scientific publications.

### 4.2 Search Query Design

The search strategy consists of 20 predefined queries.

The queries were manually specified and remain fixed across executions to improve consistency and avoid variability associated with dynamically generated search expressions.

Each query is executed independently against OpenAlex. Retrieved records are consolidated into a common collection and deduplicated using their OpenAlex identifiers.

The predefined queries are:

| ID | Search Query |
|---|---|
| Q01 | IT Operations artificial intelligence education curriculum readiness |
| Q02 | Generative AI IT service management training competency assessment |
| Q03 | incident management problem management large language models operational complexity |
| Q04 | AIOps root cause analysis anomaly detection cognitive demand operators |
| Q05 | IT infrastructure automation GenAI agents workforce preparation |
| Q06 | ITOps skill requirements solution architecture capacity availability management |
| Q07 | IT service desk automation Generative AI educational framework |
| Q08 | security operations center AI integration human factors decision making |
| Q09 | IT configuration management change control machine learning training |
| Q10 | Retrieval-Augmented Generation IT operations knowledge management workforce |
| Q11 | ITOps task complexity human operators technical cognitive demands |
| Q12 | Generative AI tools IT operations capabilities limitations adoption |
| Q13 | workplace training IT operations artificial intelligence competencies learning outcomes |
| Q14 | gaps mismatches IT operations complexity GenAI capabilities education |
| Q15 | observability log analysis AI agents incident remediation training |
| Q16 | IT service management education emerging technology monitoring skills |
| Q17 | ITOps automation workforce readiness curriculum higher education |
| Q18 | LLM based AI agents IT operations enterprise architecture |
| Q19 | IT operations problem management automated reasoning training |
| Q20 | IT service level management security operations AI readiness |

### 4.3 Retrieval and Deduplication

The retrieval procedure follows these steps:

1. Load the predefined search query collection.
2. Execute each query against OpenAlex.
3. Retrieve bibliographic records according to the configured maximum number of results per query.
4. Consolidate the results from all queries.
5. Identify duplicate records using their OpenAlex identifiers.
6. Retain a unique collection of retrieved publications.

The publication-year range is defined through the research configuration (2023 to 2026).

The same configured year range is incorporated into the research protocol and used during the review process.

### 4.4 Search Strategy Reproducibility

The fixed query collection is maintained as a configuration component of the orchestrator.

For the best reproducibility, the following information should be preserved for each execution:

- Search query collection and version.
- Publication-year range.
- Search execution date.
- OpenAlex retrieval configuration.
- Maximum results per query.
- Number of records retrieved.
- Number of unique records after deduplication.

## 5. Eligibility Criteria

Studies are selected according to predefined inclusion and exclusion criteria.

### 5.1 Inclusion Criteria

A study is eligible when it satisfies the applicable criteria below:

**IC1 – Publication Period**

Published within the configured publication-year range.

**IC2 – Language and Accessibility**

Written in English, with sufficient accessible information to assess relevance and extract substantive findings.

**IC3 – Eligible Publication Types**

Eligible sources include:

- Peer-reviewed journal articles.
- Conference papers.
- Relevant systematic, scoping, or mapping reviews.
- Dissertations.
- Technical or industry reports.
- Dissertations, and technical or industry reports may be included when they provide substantive, traceable technical, empirical, or educational evidence.

Publication type and peer-review status must be recorded separately.

**IC4 – Contribution to the Research Scope**

Provides a substantive contribution to at least one of the two evidence dimensions:

- The IT Operations tasks that use AI and adoption level.
- Generative AI tools and their application in IT Operations.

**IC5 – Operational Evidence**

The study must provide evidence about relevant characteristics, challenges, risks, decision-making demands, or other operational demands.

**IC6 – Generative AI Evidence and AI Techniques**

For the GenAI dimension, examines Generative AI, Large Language Models, LLM-based assistants, or AI agents developed, evaluated, or deployed for a relevant IT Operations task or AI complementary techniques.

The study must report at least one relevant capability, use case, limitation, risk, evaluation result, or adoption context.

**IC8 – Evidence Sufficiency**

Provides enough methodological, technical, operational, or educational detail to support evidence extraction for at least one research question.

### 5.2 Exclusion Criteria

Studies are excluded when they meet any of the following conditions:

**EC1 – Lack of Relevance**

Studies unrelated to IT Operations tasks or to the preparation of learners for relevant operational work, including general AI education with no meaningful operational connection.

**EC2 – Superficial Contribution**

Studies that mention IT Operations, GenAI, education, or training only superficially without substantive findings relevant to any research question.

**EC3 – Non-substantive Publications**

Opinion pieces, editorials, or promotional material that provide no substantive conceptual, technical, empirical, operational, or educational contribution.

**EC4 – Invalid or Ineligible Records**

Duplicate records, publications outside the configured publication-year range, and records that do not meet the language or evidence requirements.


## 6. Study Selection Process

The study selection process is organized into independent screening and adjudication stages.

### 6.1 Initial Screening

The Screening Agent evaluates article records against the research protocol and eligibility criteria.

The initial screening uses available bibliographic information, including titles and abstracts.

Each reviewer independently evaluates the supplied records and produces structured screening decisions.

### 6.2 Full-text Screening

Records proceeding to full-text assessment are evaluated using the available full-text content.

When a full-text file is available, the pipeline extracts a text excerpt subject to the configured maximum character limit.

If the full-text file cannot be read, an empty excerpt is supplied to the model. The availability and limitations of the supplied evidence must therefore be considered when interpreting the screening decision.

### 6.3 Independent Review

The screening architecture supports two reviewers.

The reviewers evaluate the same article records independently.

Their decisions are subsequently compared to identify disagreements.

### 6.4 Adjudication

The Adjudicator Agent receives:

- Original article metadata.
- Primary reviewer decision.

It evaluates disagreements using the supplied article metadata and abstract and explains the rule applied to resolve each case.

The adjudication process is designed to avoid automatically accepting either reviewer's decision.

### 6.5 Data Integrity

The pipeline preserves the original OpenAlex identifiers independently of the LLM-generated response.

Screening decisions are associated with the original articles through their position in the submitted batch.

The implementation validates that exactly one decision is returned for each article and restores the authoritative OpenAlex identifier from the original article object.

## 7. Evidence Extraction and Classification

### 7.1 AI-assisted Extraction

The Metadata Agent extracts structured evidence from article metadata, abstracts, and available full-text content.

The extraction process covers:

- Study design.
- AI technologies and techniques.
- IT Operations skills and roles.
- Operational use cases.
- Educational contexts.
- Learners and trainees.
- Targeted competencies.
- Learning outcomes.
- Assessment methods.
- Educational outcome results.
- Taxonomic mappings.

The extraction process must not generate unsupported participants, outcomes, assessment results, quotations, deployment status, or taxonomy mappings.

### 7.2 Evidence Dimensions

Extracted findings are associated with the following dimensions:

| Dimension | Description |
|---|---|
| Operational tasks | Characteristics, demands, challenges, and risks of IT Operations tasks. |
| GenAI tools and adoption | AI technologies, techniques, capabilities, limitations, risks, and adoption contexts. |

The extraction process distinguishes dimensions explicitly addressed by the source from analytical relationships proposed by the review.

### 7.3 Evidence Levels

Three evidence levels are used to distinguish source-reported findings from review-derived interpretations.

| Code | Evidence Level | Interpretation |
|---|---|---|
| DE | Direct Educational Evidence | Educational activities, learners, competencies, learning outcomes, or educational evaluations explicitly addressed by the source. |
| EO | Operational Evidence | Operational tasks, AI capabilities, limitations, deployment, or performance evidence reported by the source. |
| PA | Proposed Analytical Mapping | Potential educational implications or mappings analytically proposed by the review. |

Multiple labels may be assigned to a study.

For example, `EO; PA` indicates that a study reports operational evidence that is subsequently used to propose potential educational implications.

PA must never be presented as a source-reported finding or validated educational intervention.

### 7.4 Educational Evidence Extraction

The educational extraction includes:

- Education evidence type.
- Learners or trainees.
- Educational context.
- Competencies targeted.
- Learning outcomes.
- Assessment methods.
- Reported educational results.
- Proposed competencies.
- Proposed learning outcomes.
- Proposed assessment activities.

Source-reported educational findings and review-proposed mappings are stored separately.

Operational performance metrics must not be interpreted as learning outcomes.

### 7.5 Taxonomic Mapping

The review uses the supplied taxonomy to associate extracted evidence with relevant professional skills and knowledge areas.

The mapping process includes:

**Anderson–Krathwohl:** Cognitive process levels:

- Remember.
- Understand.
- Apply.
- Analyze.
- Evaluate.
- Create.

**O*NET:** see supplementary material.

Mappings must be supported by the tasks, competencies, or learning activities described in the source.

For operational-only studies, educational mappings may be proposed when justified by the evidence. Such mappings must be explicitly identified as PA.

### 7.6 Mapping Validation

The pipeline applies programmatic validation to the extracted taxonomy values.

Anderson–Krathwohl levels and evidence labels are restricted to their predefined categories.


Mapping confidence is recorded separately from methodological study quality.

## 8. Methodological Quality Assessment

### 8.1 Assessment Framework

The Quality Agent evaluates methodological quality using ten predefined criteria.

Each criterion is scored from 0 to 2.

| ID | Criterion | Maximum Score |
|---|---|---:|
| Q01 | Objective clarity | 2 |
| Q02 | Research questions or hypotheses clarity | 2 |
| Q03 | Methodological description | 2 |
| Q04 | Data and sample description | 2 |
| Q05 | Appropriateness of analysis | 2 |
| Q06 | Empirical evidence | 2 |
| Q07 | Reproducibility and transparency | 2 |
| Q08 | Reported limitations | 2 |
| Q09 | Validity threats | 2 |
| Q10 | Conclusions supported by evidence | 2 |
| | **Total** | **20** |

A score of zero is assigned when a criterion is not supported by the supplied evidence.

The assessment does not reward journal or conference prestige, citation counts, or publisher reputation.

### 8.2 Quality Classification

The resulting scores are classified as follows:

| Total Score | Quality Level |
|---|---|
| 16–20 | High |
| 10–15 | Medium |
| 0–9 | Low |

### 8.3 Role in the Evidence Synthesis

Methodological quality is assessed separately from study relevance and AI adoption maturity.

Studies with scores below 10 are retained in the exported dataset but excluded from the quality-qualified evidence synthesis.

This distinction preserves the assessment results and allows the methodological filtering process to be inspected independently.

## 9. AI Adoption Maturity Assessment

### 9.1 Adoption Classification

The Adoption Agent assesses the maturity of AI adoption using explicit evidence from each study.

The following levels are defined:

| Level | Description |
|---|---|
| Conceptual | Conceptual proposals or discussions without demonstrated implementation. |
| Experimental | Experimental evaluation of an AI approach. |
| Proof of Concept | A proof-of-concept implementation demonstrating technical feasibility. |
| Pilot | A limited pilot implementation in a relevant environment. |
| Production | Explicit evidence of operational deployment. |
| Organizational adoption | Sustained organizational integration, governance, or operational metrics. |
| Unknown | Insufficient evidence to establish an adoption level. |

### 9.2 Evidence Requirements

The classification must be supported by explicit information reported in the source.

In particular:

- Conceptual proposals must not be interpreted as actual adoption.
- Experimental results must not automatically be classified as production.
- Production requires explicit operational deployment.
- Organizational adoption requires evidence of sustained integration, governance, or operational metrics.
- Missing evidence must not be inferred.

### 9.3 Adoption Evidence Score

In addition to the maturity category, the agent provides an evidence score between 0 and 10 and exact short quotations when available.

The evidence score represents the support available for the adoption assessment and must not be confused with the methodological quality score.

## 10. Evidence Synthesis

### 10.1 Integrated Analysis

The Synthesis Agent integrates the structured records generated by the preceding stages.

The synthesis addresses the two research questions and examines relationships between the two evidence dimensions.

The analysis considers:

- Operational tasks and their technical and cognitive demands.
- GenAI technologies, AI techniques, capabilities, limitations, and risks.
- Reported adoption maturity.
- Educational and workplace-training approaches.
- Competencies and learning outcomes.
- Methodological quality.
- Evidence gaps and potential mismatches.

### 10.2 Research Question Mapping

The synthesis must return exactly one answer for each research question.

Each answer must preserve the original research question wording and include supporting OpenAlex identifiers when the supplied records directly support the findings.

Supporting study identifiers must not be invented.

### 10.3 Distinguishing Evidence from Interpretation

The synthesis must preserve the distinction between:

- Direct educational findings (DE).
- Operational findings (EO).
- Review-derived educational proposals (PA).

Operational evidence may inform educational implications, but it must not be presented as evidence of educational effectiveness.

When direct educational evidence is limited, this limitation must be explicitly reported.

### 10.4 Research Intensity and Adoption

Research activity must be distinguished from actual implementation maturity.

The number of publications addressing a particular technology or use case does not demonstrate that the technology has achieved production or organizational adoption.

Similarly, methodological quality and adoption maturity are separate assessment dimensions.

### 10.5 Evidence Gaps

The synthesis examines gaps between:

1. The demands of operational tasks.
2. The capabilities and limitations of AI approaches.
3. The competencies and educational approaches available to prepare future professionals.

The resulting analysis must be grounded in the included evidence and clearly distinguish reported findings from analytical interpretations.

## 11. Methodological Limitations

The methodology has limitations that should be considered when interpreting the findings.

### 11.1 Retrieval Coverage

The search strategy relies on OpenAlex and a predefined set of 20 queries.

Although the queries cover complementary aspects of AI-assisted IT Operations, relevant studies may not be retrieved because of terminology differences, indexing limitations, or incomplete database coverage.

The fixed query collection improves consistency across executions but does not guarantee exhaustive retrieval.

### 11.2 Full-text Accessibility

The availability of full-text documents may vary across publications.

When full text is unavailable, some screening and extraction decisions may rely on abstracts or limited source information.

This can affect the depth and completeness of the extracted evidence.

### 11.3 AI-assisted Extraction and Classification

The use of LLMs introduces the possibility of extraction errors, incorrect mappings, and inconsistent interpretations.

Human inspection of a random subset and the validation of structured outputs help mitigate these risks. However, because not every extracted record is individually verified, residual errors may remain.


### 11.4 Evidence Imbalance

The available literature may provide substantially more operational and technical evidence than direct educational evidence.

Consequently, proposed educational mappings (PA) must remain distinguishable from direct educational findings (DE).

The absence of direct educational evidence should not be interpreted as proof that a particular educational approach does not exist.

### 11.5 Adoption Evidence

Adoption maturity is assessed using explicit evidence reported by the studies.

Some publications may describe technical capabilities without providing enough information about real-world deployment or organizational integration.

Such cases may receive lower maturity classifications or an Unknown designation even when the proposed technology appears technically promising.
