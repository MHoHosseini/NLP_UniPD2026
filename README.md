# NLP_UniPD2026

## Lab 3: Natural Language Generation 📝

### Overview
This lab explores the fundamental mechanics of Natural Language Generation (NLG), contrasting traditional statistical language modeling with modern Large Language Models (LLMs). The project is divided into two main parts: building an N-gram model from scratch for text generation, and leveraging the probability distributions of an LLM for typo detection.

### Topics Covered
* **N-gram Language Models:** * Building Unigram, Bigram, and Trigram frequency distributions using `nltk` and `collections.Counter`.
  * Calculating Maximum Likelihood Estimates (MLE) to create probability matrices.
* **Decoding Strategies:** * Implementing **Greedy Decoding** (always selecting the most probable next word) and analyzing its tendency to get stuck in repeating loops.
  * Implementing **Stochastic Decoding** (probabilistic sampling using weighted random choices) to generate more varied, human-like text.
* **Stupid Backoff & Perplexity:** * Designing a backoff algorithm with an $\alpha$ (alpha) penalty parameter to handle Out-Of-Vocabulary (OOV) contexts.
  * Evaluating model performance and sequence probability using **Perplexity**.
* **LLM Probability Distributions (Typo Detection):** * Utilizing Large Language Models to analyze threshold-based differences in log-probabilities.
  * Applying these log-probabilities to detect typos and spelling errors based on linguistic and grammatical context.

### Key Skills Demonstrated
- Nested frequency distributions and efficient dictionary management in Python.
- Smoothing and backoff techniques for sparse NLP data.
- Prompting and probability extraction from Large Language Models.