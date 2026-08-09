# Harnessing Blockchain for Emotion Identification: An Edge-Compatible Privacy-Preserving Framework (Partial) 

This repository contains the code, data, and supplementary materials for the paper titled: "Harnessing Blockchain for Emotion Identification: A Novel Edge-Compatible Privacy-Preserving Framework."

The project proposes and validates an integrated system for offline Natural Language Processing (NLP) emotion identification combined with identity verification via the Ethereum blockchain (ERC-725 standard).

## Key Contributions
* **Privacy-Preserving Edge AI:** Implementation of a highly optimized DistilRoBERTa model for high-accuracy, low-latency emotion classification entirely on an edge device (Raspberry Pi 4).
* **Synthetic Dataset:** Generation script and the resulting 21,000-sentence English dataset used for training and benchmarking.
* **Verifiable Identity:** Cryptographic hashing (SHA-3) of emotion vectors anchored to Decentralized Identities (DIDs) for tamper-proof data provenance.

## Repository Contents

| Directory | Description |
| :--- | :--- |
| `/data/` | Contains the generated dataset (21,000 sentences) and the raw and processed model output files. |
| `/code/` | All Python scripts for data generation, model inference, and result analysis. |
| `/doc/` | Project documents, including the final manuscript PDF. |
| `/figures/` | Visualizations and diagrams of the system architecture and key results. |

## Quick Start (Reproducing the Data)

The core synthetic dataset can be regenerated using the following script:

1.  **Dependencies:** Ensure you have the `faker` library installed (`pip install faker`).
2.  **Run Generator:** Execute the script located at `/code/testdatagenerator.py`.
    ```bash
    python code/testdatagenerator.py
    ```
    This generates the `21000emotion_test_sentences.csv` file.

## Data Details

The synthetic dataset employs a template-based generation methodology across 7 emotion classes (joy, sadness, anger, fear, surprise, disgust, neutral) to ensure a balanced, high-quality corpus for training the edge-optimized model.

## Citation

Hasan, M.S., Ahmed, A., Jabe, M.M.N. et al. Harnessing blockchain for emotion identification: A novel edge-compatible privacy-preserving framework. J. King Saud Univ. Comput. Inf. Sci. 38, 392 (2026). https://doi.org/10.1007/s44443-026-00560-6
