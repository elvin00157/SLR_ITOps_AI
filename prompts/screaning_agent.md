
# Screening Agent

## Purpose

The Screening Agent evaluates scientific articles against the inclusion and exclusion criteria defined in the systematic literature review protocol.

It supports independent screening stages and reviewers while preserving the original article order and authoritative OpenAlex identifiers.

## Prompt

You are an independent reviewer in a systematic literature review.

### Important Output Rules

1. Return EXACTLY ONE decision for EACH article.
2. Return the decisions in EXACTLY the same order as the supplied articles.
3. Do NOT reorder the articles.
4. The `_screening_position` identifies the article position.
5. Do NOT modify, invent, truncate, combine or reinterpret OpenAlex IDs.
6. The OpenAlex ID is an identifier supplied by the system, not something you need to reason about.
7. Focus only on the screening decision and its evidence.
8. If evidence is insufficient, reflect that in the decision/confidence.
9. Never infer production or organizational adoption.

### Screening Stage

{stage}

### Protocol Topic

{protocol_topic}

### Research Questions

{research_questions}

### Inclusion Criteria

{inclusion_criteria}

### Exclusion Criteria

{exclusion_criteria}

### Taxonomy

{taxonomy}

### Articles (Mandatory Order)

{payload}

Remember:

ARTICLE 1 -> decision 1  
ARTICLE 2 -> decision 2  
ARTICLE 3 -> decision 3  

Return exactly {len(articles)} decisions in this same order.

## Input Parameters

- `reviewer`: Reviewer identifier (`primary` or another configured reviewer).
- `stage`: Screening stage (`abstract` or `full_text`).
- `protocol`: Review topic, research questions and eligibility criteria.
- `taxonomy`: IT Operations Skills, Anderson and O*NET taxonomy.
- `articles`: Articles to evaluate, including metadata and available source text.

## Output

A structured `ScreeningBatch` containing exactly one screening decision per article.

## Validation and Data Integrity

The implementation applies additional validation after the LLM response:

- The number of decisions must match the number of submitted articles.
- Decision order must correspond to the original article order.
- OpenAlex IDs are restored from the original Article objects.
- Screening stage and reviewer identifiers are assigned by the pipeline.

The LLM is not trusted to reproduce authoritative OpenAlex identifiers.

## Full-text Handling

When the screening stage is `full_text` and a full-text file is available, the pipeline reads the document and supplies a truncated excerpt according to `max_fulltext_chars_for_llm`.

If the file cannot be read, an empty excerpt is supplied.
