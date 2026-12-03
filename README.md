# A Role-Locked Multi-Agent LLM System for Clinical Dialogue: A Feasibility Study

This repository accompanies the manuscript:

**A Role-Locked Multi-Agent LLM System for Clinical Dialogue: A Feasibility Study**

submitted to *Intelligence-Based Medicine*.

## Overview

This study investigates the feasibility of a role-locked, multi-agent large language model (LLM) framework for generating believable, coherent and role-consistent simulated clinical dialogue.

The framework models a multi-party emergency department interaction using separate LLM agents representing a doctor, patient, and nurse. Each agent is assigned a defined conversational role and operates within explicit role constraints. Generated conversations are evaluated using independent scoring by two human evaluators (one involved in system development) and an automated LLM-based evaluation framework.

The study also includes an exploratory comparison with a single-agent implementation generating the complete clinical interaction. The comparison concerns the specific implementations evaluated rather than isolating the effect of multi-agent architecture. Clinical validity and educational effectiveness were not evaluated.

## Reproducibility Materials

The accompanying **Supplementary Methods and Reproducibility Materials** document provides detailed information required to understand and reproduce the experimental framework, including:

- multi-agent system architecture and conversation workflow;
- exact role-specific prompts used for the doctor, patient, and nurse agents;
- model identifiers and generation configurations;
- role-guard rules, validation procedures, retry logic, and fallback behaviour;
- conversational context and turn-management procedures;
- single-agent comparator configuration and exact prompt;
- automated GPT-4o evaluation prompt, rubric, and structured output specification;
- statistical analysis methodology; and
- representative fully synthetic clinical conversations.

## Models

The multi-agent framework used the following models:

| Role | Model |
|---|---|
| Doctor | `gpt-4.1-mini-2025-04-14` |
| Patient | `claude-haiku-4-5-20251001` |
| Nurse | `gemini-3.1-flash-lite` |
| Automated evaluator | GPT-4o |
| Single-agent comparator | `claude-haiku-4-5-20251001` |

The use and configuration of these models are described in detail in the accompanying supplementary material.

## Repository Status

This repository is being developed as the public reproducibility archive accompanying the study.

The [Supplementary Methods and Reproducibility Materials](IBMED_Supplementary_Methods_Reproducibility.pdf) are currently available.

The following statistical reproducibility materials are available:

| File | Purpose |
| --- | --- |
| [per_conversation_ratings.csv](per_conversation_ratings.csv) | Per-conversation human and automated ratings for the multi-agent study. |
| [LLM1_AI_Human_Agreement_Reproducibility.ipynb](LLM1_AI_Human_Agreement_Reproducibility.ipynb) | Executable Jupyter notebook reproducing the AI–human agreement analysis. |

## Statistical Reproducibility

Download the notebook and CSV into the same directory, open the notebook in Jupyter, and run the cells in order. The notebook requires NumPy, pandas, scikit-learn and Jupyter/IPython. It reproduces Table 2, including weighted kappa, paired bootstrap confidence intervals and observed agreement statistics. The analysis uses archived ratings and does not require LLM API calls or API credentials.

Additional study-specific source code, conversation-generation and evaluation notebooks, and synthetic conversation data will be added progressively as curation and documentation are completed.

## Data

All clinical conversations used in this study were generated synthetically.

**No real patient data, electronic health records, or patient-identifiable information were used in the generation or evaluation of the conversations.**

Representative synthetic conversations are provided in the supplementary material. The per-conversation ratings CSV contains human and automated evaluation scores rather than patient records. Additional synthetic conversation data will be added as part of the wider reproducibility release.

## Supplementary Material

The supplementary material should be consulted alongside the manuscript for detailed implementation and reproducibility information.

**[Supplementary Methods and Reproducibility Materials](IBMED_Supplementary_Methods_Reproducibility.pdf)**  
*A Role-Locked Multi-Agent LLM System for Clinical Dialogue: A Feasibility Study*

## Citation

Citation information will be added following publication.

## Contact

Questions regarding the study or reproducibility materials should be directed to the corresponding author.

## Repository Development

This repository documents the research implementation evaluated in the accompanying manuscript. It is intended to support scientific transparency and reproducibility and should not be interpreted as a production clinical system or a validated clinical decision-support tool.
