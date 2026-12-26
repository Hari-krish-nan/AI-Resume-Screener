# AI Resume Screener (Prototype)

Exploratory AI/ML prototype built during a 2-month online internship at Edutez to demonstrate basic resume-matching and ranking workflows against a sample job description.

## Overview
- Preprocesses simulated resume samples and ranks candidates by similarity to a job description, paired with a small baseline neural check
- Built with LLM-assisted scaffolding as an educational workflow prototype rather than a production hiring system
- Keeps data/artifacts scoped to local runs without external recruiting data

## Scope & Limitations
- Uses synthetic sample resumes and derived similarity targets rather than real-world hiring data or a validated recruiting model
- Intended strictly for demonstration and learning—not for automated hiring decisions

## Pipeline & Dependencies
- Stack: Python, `pandas`, `numpy`, `spacy` (`en_core_web_sm`), `scikit-learn` (TF-IDF + cosine similarity), `tensorflow`/Keras (baseline check), `matplotlib`/`seaborn`.
- Quickstart:
  ```bash
  pip install pandas numpy spacy scikit-learn tensorflow matplotlib seaborn
  python -m spacy download en_core_web_sm
