# Awesome Synthetic Code Data 🧬💻

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of awesome synthetic code datasets and papers for training large language models. This repository focuses on methodologies for generating high-quality, verifiable synthetic data for code generation, instruction tuning, and reinforcement learning.

## Table of Contents

- [Key Concepts](#key-concepts-in-synthetic-code-data-generation)
- [Surveys](#surveys)
- [Papers & Datasets](#papers--datasets)
- [Common Themes & Takeaways](#common-themes--takeaways)
- [Contributing](#contributing)

## Key Concepts in Synthetic Code Data Generation

The generation of high-quality synthetic code data often follows a pipeline with these key stages:

1.  **Seed Problem Generation**: Starting with a set of seed problems (e.g., from platforms like LeetCode, Codeforces, or existing datasets like APPS and TACO), new and diverse problems are generated. The goal is to create a large pool of questions that are similar in style and difficulty to the seed problems.

2.  **Test Case Generation**: For each generated problem, a comprehensive suite of test cases is created. These test cases should be diverse in content, scale, and complexity to rigorously evaluate the correctness of a generated solution.

3.  **Verified Solution Generation**: A correct solution is generated for each problem. This solution must pass all the generated test cases. This step is crucial for creating reliable datasets for supervised fine-tuning (SFT) and for providing accurate reward signals in reinforcement learning (RL).

---

## Surveys

-   **Title**: [Synthetic Data Generation Using Large Language Models: Advances in Text and Code](https://arxiv.org/abs/2407.08445)
    -   **Summary**: This paper provides a comprehensive overview of the state-of-the-art in synthetic data generation using LLMs, with a focus on text and code. It covers various techniques like prompt-based generation, RAG, and iterative self-refinement.

---

## Papers & Datasets

Here is a list of influential papers and datasets in the field of synthetic code data generation.

### Self-Instruct & Code Alpaca

-   **Paper**: [Self-Instruct: Aligning Language Model with Self Generated Instructions](https://arxiv.org/abs/2212.10560)
-   **Project**: [Code Alpaca](https://github.com/sahil280114/codealpaca)
-   **Summary**: The Self-Instruct paper introduces a framework for using an LLM to generate its own instruction-following data. Code Alpaca is a project that applies this methodology to code, creating a dataset of 20,000 instruction-following examples for code generation tasks. This is a prime example of using synthetic data for instruction tuning.

### KODCODE: A Diverse, Challenging, and Verifiable Synthetic Dataset for Coding

-   **Paper**: [https://arxiv.org/abs/2405.15951](https://arxiv.org/abs/2405.15951)
-   **Summary**: KODCODE introduces a pipeline for creating a diverse and challenging synthetic dataset for coding. It starts with seed datasets like LeetCode, Codeforces, APPS, TACO, and CodeContests. The core idea is to use a model to generate new questions that are stylistically similar to the seed questions. The generated solutions are verified against generated test cases.
-   **Key Findings**:
    -   The paper presents different versions of the dataset: `KOD-V1` (the original), `SFT` (distilled versions), and `Light` (a random sample).
    -   The authors found that fine-tuning on their SFT dataset resulted in improvements on only a few tasks, with performance even decreasing on a "hard" subset.
    -   Similarly, reinforcement learning showed only marginal gains.

### rStar-Coder: Scaling Competitive Code Reasoning with a Large-Scale Verified Dataset

-   **Paper**: [https://arxiv.org/abs/2407.04733](https://arxiv.org/abs/2407.04733)
-   **Summary**: This paper addresses the scarcity of high-difficulty code datasets with verifiable test cases. It introduces a large-scale dataset with 418K competition-level problems, 580K solutions with long reasoning chains, and rich test cases.
-   **Key Contributions**:
    -   Highlights the limitation of existing datasets: human-curated ones lack test coverage, while other synthetic datasets are too simple (function-level) and don't require extensive test cases.
    -   Emphasizes the same three-step generation pipeline: seed problems, diverse test case generation, and verified solution generation.

### ACECODER: Acing Coder RL via Automated Test-Case Synthesis

-   **Paper**: [https://arxiv.org/abs/2407.05745](https://arxiv.org/abs/2407.05745)
-   **Summary**: ACECODER focuses on improving Reinforcement Learning for code generation. The core problem it tackles is the lack of supervised signals for RL. The proposed solution is to synthesize a dataset by having a model generate both problems and solutions. Test cases are then generated to evaluate the solutions.
-   **Methodology**:
    -   Instead of relying on binary rewards from test cases directly, ACECODER uses the pass rate to train a separate reward model.
    -   This reward model is then used for sampling techniques like "best-of-n".
    -   The paper highlights the importance of data filtering, using only the 25% of questions with the lowest pass rates and highest variance to create a "hard" subset for training. This ensures the model trains on challenging and diverse problems.
-   **Key Findings**:
    -   Similar to KODCODE, the performance improvement from RL was found to be small.

---

## Common Themes & Takeaways

-   **RL is not a silver bullet**: Multiple papers show that simply applying RL on top of a strong base model yields marginal improvements in code generation capabilities.
-   **Data Quality is Key**: The quality and difficulty of the training data are paramount. Techniques like filtering for harder examples (as in ACECODER) seem crucial for effective training.
-   **Verification is Crucial**: The most valuable synthetic datasets are those with solutions that have been rigorously verified against a diverse set of test cases.

---

## Contributing

Contributions are welcome! If you know of a paper, dataset, or tool that should be on this list, please open an issue or submit a pull request.