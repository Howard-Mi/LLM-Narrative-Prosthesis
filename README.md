# LLM Narrative Prosthesis

Code and supplementary materials for:

Can Large Language Models Detect Narrative Prosthesis? A Computational Study of Disability Representation in Western Fiction
Authors: Hanwen Mi, Zhenxing Miao, Zhen Sun, and Weiwei Han

# Overview

This project examines how large language models (LLMs) identify disability representation and the narrative functions of disability in literary passages.

The study combines structured human annotation, comparative model evaluation, and exploratory qualitative analysis of model-generated explanations. A central concern is the distinction between agreement with an adjudicated human reference and the textual defensibility of a literary interpretation.

The annotation framework is informed by Mitchell and Snyder’s *Narrative Prosthesis: Disability and the Dependencies of Discourse* (2000). The seven narrative-function categories are a study-specific operationalization, not a predefined taxonomy proposed by Mitchell and Snyder.

# Study Design

- **Initial corpus:** 130 English-language passages from 20 works of fiction, purposively selected in two stages.
- **Text source:** Project Gutenberg, including an English translation of *Notre-Dame de Paris*.
- **Human annotation:** Two authors independently annotated the passages; a third reviewed all passages and adjudicated the annotations.
- **Evaluation corpus:** 128 passages retained after excluding two passages with unresolved disagreement.
- **Primary models:**
  - GPT-5 mini
  - Gemini 3 Flash Preview
  - Claude Haiku 4.5
  - DeepSeek V3.1
- **Prompting conditions:** Zero-shot classification and classification with structured textual evidence and rationales, referred to as chain-of-thought (CoT) prompting in the manuscript.
- **Additional analyses:** Human annotation uncertainty, an exploratory GPT-5 mini–GPT-5.5 comparison, and qualitative coding of CoT explanations.

The corpus is a purposive analytical sample. Its label frequencies should not be interpreted as prevalence estimates for Western fiction.

## Annotation Framework

Each passage is assessed using nine binary labels:

| Label | Description |
|---|---|
| DR | Disability representation |
| NP | Overall Narrative Prosthesis |
| NP1 | Plot development |
| NP2 | Characterization |
| NP3 | Moralization |
| NP4 | Transformation |
| NP5 | Sacrifice or heroism |
| NP6 | Symbolic representation |
| NP7 | Narrative resolution |

The seven narrative functions are non-mutually exclusive.

The intended annotation hierarchy requires:

- If DR = 0, NP and NP1–NP7 are all 0.
- If NP = 0, NP1–NP7 are all 0.
- If any narrative function = 1, both DR and NP are 1.

The supplementary annotation manual provides the operational definitions and guidance for boundary cases. Model outputs violating these constraints were flagged and retained without automatic correction in the reported evaluation.

## Repository Contents

| Item | Description |
|---|---|
| `Coding/` | Code supplied for the study. Script-specific descriptions and execution instructions will be added below. |
| Supplementary prompt wording document | Instructions and output requirements used for model annotation. |
| `Supplementary annotation manual.docx` | Human annotation definitions and guidance. |

The files currently provided should not be assumed to constitute a complete reproduction package for every analysis and figure. The scope of the available code will be specified in the release documentation.

## Evaluation

Model predictions are compared with the adjudicated human reference using:

- Label-specific precision, recall, and positive-class F1;
- Nine-label Macro-F1;
- Seven-function Macro-F1;
- Exact-match agreement across all nine labels;
- False-positive and false-negative counts;
- Paired disagreement transitions between prompting conditions.

Macro-F1 is the unweighted mean of the corresponding label-specific F1 scores. The seven-function evaluation includes all retained passages rather than only passages with positive DR or NP labels.

Comparisons are descriptive. Multiple labels from the same passage, and passages from the same literary work, should not be treated as independent observations.

## Qualitative Analysis of Explanations

The exploratory qualitative analysis covers CoT model–passage responses with at least one label differing from the adjudicated reference.

There are **368 model–passage responses**, spanning **106 distinct passages** and containing **1,218 individual label disagreements**. Each response receives one primary category from the mutually exclusive E1–E10 framework, supported by evidence and a written rationale.

The categories address evidence use, metaphor, referent identification, temporal interpretation, functional distinctions, symbolic interpretation, extra-textual inference, defensible alternative readings, and indeterminate cases.

Category percentages describe the distribution of primary explanation-level assignments. They are not model accuracy estimates. A response classified as a defensible alternative interpretation does not establish that every disputed label in that response is justified.

## Running the Code

Model access in the study was through OpenRouter. Running API requests requires appropriate credentials and may incur charges. Keep credentials outside publicly shared code and notebook outputs.

The exact model identifiers, access dates, generation settings, and retry procedures should accompany the released code. New API runs may produce different outputs because of generation variability or changes in model availability and implementation.

## Interpretation and Limitations

- The adjudicated reference is an operational basis for comparison, not an exhaustive account of all defensible literary interpretations.
- False positives and false negatives indicate disagreement with that reference; they do not automatically establish interpretive invalidity.
- Generated explanations are evaluated as textual outputs, not as direct evidence of a model’s internal reasoning.
- Rare positive labels and differences in subgroup composition affect the interpretation of F1 scores.
- The study evaluates selected passages within a defined evidence window, rather than complete novels.

## Citation

A final citation will be added when publication details are available.

For now, the manuscript can be identified as:

Mi, H., Miao, Z., Sun, Z., & Han, W. *Can Large Language Models Detect Narrative Prosthesis? A Computational Study of Disability Representation in Western Fiction*. Manuscript.

Please cite the relevant archived data or software version when using released research materials.

## Contact

Please use GitHub Issues for questions about the available code and materials.
