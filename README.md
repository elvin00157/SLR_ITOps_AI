# Preparing IT Operations Professionals for AI: An Occupational Task-Based Systematic Literature Review

## Overview

This repository provides the research materials associated with a systematic literature review (SLR) on Generative AI and AI-assisted IT Operations, with particular attention to operational applications, AI techniques, adoption evidence, and educational implications.

The repository is intended to support research transparency and facilitate the consultation and reuse of selected methodological resources and research data.


## Research Scope

The review investigates how Generative AI is being applied in IT Operations and examines the available evidence concerning:

- **Operational applications:** IT Operations activities and use cases addressed by the reviewed studies and AI adoption level.
- **AI techniques and approaches:** Generative AI , AI techniques, models, tools, and complementary technical approaches reported in the literature.

Complementary evidence:

- **Adoption evidence:** the reported maturity of AI applications, ranging from conceptual proposals and experiments to production and organizational adoption.
- **Educational evidence:** documented educational and workplace training approaches, competencies, learning outcomes, and related evidence.


## Research Methodology

The review follows a structured systematic literature review process based on predefined search strategies, screening criteria, and evidence extraction procedures.

An AI-assisted workflow was used to support selected research activities, including literature retrieval, screening, metadata processing, quality assessment, adoption classification, and evidence synthesis.

The workflow combined the OpenAlex scholarly metadata service with Google's Gemini models to support selected tasks. Human supervision and validation were incorporated into the process.

The methodological decisions, screening procedures, assessment criteria, and analytical definitions are documented in:

- [`methodology.md`](methodology.md) — Detailed description of the review methodology and research procedures.

## Repository Contents

The repository is organized around the following research materials:

| Resource | Description |
|---|---|
| `methodology.md` | Detailed documentation of the SLR methodology and procedures |
| `prompts/` | Markdown files documenting prompts used by the AI-assisted research workflow |
| `data/` | Research datasets and associated documentation |
| `supplementary_analysis/` | Documentation and selected resources |

The exact files available in each directory are described in their respective README files.


## AI-assisted Research Prompts

The `prompts/` directory contains the Markdown documentation of prompts used to support selected stages of the review workflow.

These materials describe the instructions provided to AI agents for activities such as screening, adjudication, metadata processing, quality assessment, adoption classification, and evidence synthesis.


## Research Data

The `data/` directory contains the consolidated and enriched dataset resulting from the SLR.

In addition to bibliographic metadata and the information extracted from the reviewed studies, the dataset includes derived fields and classifications generated throughout the research process. These include:

- **Bibliographic and study information:** publication metadata, study characteristics, and identification records.
- **Screening and eligibility:** screening decisions and inclusion/exclusion information.
- **Operational evidence:** extracted IT Operations activities, use cases, and related evidence.
- **AI technologies and techniques:** identified AI models, tools, techniques, and approaches.
- **Quality assessment:** individual criterion scores, total scores, and quality classifications.
- **AI adoption:** adoption stages, supporting evidence, and associated classifications.
- **Educational evidence:** educational contexts, learners, targeted competencies, learning outcomes, assessment methods, and related classifications.
- **O*NET occupational mapping:** occupational profiles, task associations, mapping types, supporting evidence, and related mapping information based O*NET (n.d).
- **Anderson–Krathwohl taxonomy:** cognitive process classifications associated with the educational information based in Anderson et al (2001).


The dataset therefore brings together the information extracted from the reviewed studies.

Not all fields have the same evidential status. Some represent information explicitly reported in the original studies, while others correspond to classifications, mappings, or analytical interpretations produced during the review process. These distinctions should be considered when interpreting or reusing the data.

The methodological documentation and supplementary analysis READMEs provide further information about the extraction procedures, classification criteria, and limitations of these fields.

## Supplementary Analytical Resources


The supplementary resources include:

### O*NET Occupational Profiles and Task Catalog

The `supplementary_analysis/onet/` directory contains a JSON catalog of eight selected IT-related occupational profiles and their associated task statements.

The catalog provides a reference for exploring associations between activities reported in the reviewed studies and occupational responsibilities.

See [`supplementary_analysis/onet/README.md`](supplementary_analysis/onet/README.md).


## Associated Publication

This repository accompanies the SLR on Preparing IT Operations Professionals for AI: An Occupational Task-Based Systematic Literature Review


## License and Use

Please consult the repository license and the documentation accompanying each dataset or resource before reuse.


## Note
In the analysis, information on skills was extracted; however, it was not relevant to the research, therefore elements related to it are not detailed.


## References

- Anderson, L. W., & Krathwohl, D. R. (Eds.). (2001). A taxonomy for learning, teaching, and assessing: A revision of Bloom's taxonomy of educational objectives*. Longman.

- National Center for O*NET Development. (n.d.). O*NET database*. https://www.onetcenter.org/database.html