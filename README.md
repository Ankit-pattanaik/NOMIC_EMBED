# Local Vector Embeddings Explorer: Nomic-Embed-Text

An interactive, bit-by-bit technical evaluation framework for exploring the architectural mechanics of the open-source `nomic-embed-text` model running locally via Ollama. 

This repository contains a production-ready Jupyter Notebook (`.ipynb`) designed to test, benchmark, and visualize the foundational parameters of advanced asymmetric embedding pipelines, context window limits, and Matryoshka Representation Learning (MRL).

---

## 🚀 Key Architectural Concepts Covered

* **Asymmetric Task Prefixing:** Evaluating the optimization variance between retrieval queries (`search_query:`) and document structures (`search_document:`).
* **Extreme Context Scalability:** Benchmarking performance stability against dense inputs leveraging the model's native 8,192 token threshold.
* **Matryoshka Dimensional Compression:** Investigating vector slicing behaviors ($768 \rightarrow 512 \rightarrow 256 \rightarrow 128$) to analyze information density preservation and relative search margins.
* **Semantic Cluster Mapping:** Compiling cross-similarity relational matrices and generating cluster heatmaps across multi-domain datasets (Cloud Infrastructure, AI Architecture, and Culinary Arts).

---

## 🛠️ Prerequisites & Local Environment Setup

This project executes completely on your local machine. No external cloud endpoints or API access keys are required.

### 1. Install & Configure Ollama
Ensure you have the Ollama background runtime engine installed and initialized:
* **Download:** [ollama.com](https://ollama.com)
* Pull the latest release of the Nomic text embedding model from your terminal:
```bash
  ollama pull nomic-embed-text
