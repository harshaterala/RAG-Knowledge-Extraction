# 🧠 Section-Aware RAG for Structured Knowledge Extraction from Scientific Articles

[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Gradio](https://img.shields.io/badge/🤗-Gradio-ff69b4)](https://gradio.app/)
[![arXiv](https://img.shields.io/badge/arXiv-2504.20119v2-red)](https://arxiv.org/abs/2504.20119v2)

> **Automatically extract 10 structured knowledge fields from scientific PDFs using section-aware retrieval and a quantised LLM — no API keys, fully reproducible.**

## 📌 Overview

Manually extracting key information from research papers (title, methodology, datasets, algorithms, results, limitations, future work, contributions, etc.) is time‑consuming and error‑prone. This project presents a **complete, open‑weight, section‑aware Retrieval‑Augmented Generation (RAG) pipeline** that reads a PDF and outputs structured JSON, a knowledge graph, and an evaluation report.

**Key innovations:**
- **Two‑pass hierarchical section segmentation** – detects evaluation subsections (e.g., “Evaluation of Generator”) inside experimental blocks.
- **Section‑aware retrieval** – searches only the most relevant sections per field, with a semantic distance threshold fallback to a global index.
- **Lightweight & reproducible** – uses Qwen2.5‑3B‑Instruct (4‑bit NF4, ~2 GB VRAM) and all‑MiniLM‑L6‑v2 embeddings; no proprietary APIs.
- **Gradio web interface** – zero‑code interaction for researchers.

---

## 🚀 Features

- ✅ **10 structured fields** extracted per paper  
  `title`, `domain`, `problem_statement`, `methodology`, `dataset`, `algorithms`, `results`, `limitations`, `future_work`, `key_contributions`
- ✅ **Section‑aware FAISS retrieval** with global fallback
- ✅ **Two‑column PDF support** (via column‑order heuristic)
- ✅ **Knowledge graph** (NetworkX + matplotlib) visualising relationships
- ✅ **Evaluation metrics** – semantic similarity (cosine) + token‑level P/R/F1
- ✅ **No‑code UI** – built with Gradio
- ✅ **Fully open‑weight** – runs in Google Colab or on your own GPU/CPU

---

## 📊 Performance Highlights

| Metric                     | Value |
|----------------------------|-------|
| **Avg. Semantic Similarity** | 0.873 ± 0.043 |
| **Avg. Token F1**            | 0.815 ± 0.061 |
| **Improvement from flat RAG** | +0.142 (p < 0.001) |
| **Processing time per paper** | ~2 min (GPU) / 3‑5 min (CPU) |
| **Manual review time saved**  | 60‑70% |

*Results averaged over 20 papers from NLP, computer vision, and materials science.*

---

## 🗂️ Repository Contents

├── Full_Pipeline_v8.ipynb # Complete pipeline code (ready to run in Colab)
├── Major_Project_Research_Paper.pdf # Full research paper describing the method
├── Project58_Major_Project_Report.docx # Detailed project report
└── README.md # This file

> **Note:** The pipeline downloads models from HuggingFace at runtime. No datasets or model weights are stored in this repository.

---

## 🛠️ How to Use

### Option 1: Google Colab (Recommended – Free GPU)

1. Open the notebook `Full_Pipeline_v8.ipynb` in Colab ([![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yourusername/RAG-Knowledge-Extraction/blob/main/Full_Pipeline_v8.ipynb) – replace with your actual link after uploading).
2. Run all cells (the notebook automatically installs dependencies).
3. In the last cell, update `pdf_path` to your PDF file (upload it to Colab).
4. Run the pipeline – the extracted JSON, evaluation table, and knowledge graph will be displayed and saved to `/content/rag_system/results/`.

### Option 2: Local Machine (Python 3.9+)

```bash
git clone https://github.com/yourusername/RAG-Knowledge-Extraction.git
cd RAG-Knowledge-Extraction
pip install -q pymupdf python-docx sentence-transformers transformers faiss-cpu torch scikit-learn pandas accelerate bitsandbytes networkx matplotlib gradio
jupyter notebook Full_Pipeline_v8.ipynb

Hardware recommendation: A GPU with at least 2 GB VRAM (e.g., NVIDIA T4, GTX 1060). CPU works but will be slower (3‑5 min per paper).

Option 3: Gradio Web UI (Built‑in)
The last cell of the notebook launches an interactive Gradio interface. Run it and you’ll get a local URL (and a public share link) where you can upload PDFs and see results immediately.

📈 Example Output
JSON (abridged):

{
  "title": "Can LLMs Be Trusted for Evaluating RAG Systems? A Survey...",
  "domain": "Information Retrieval",
  "methodology": "Systematic Literature Review (SLR)",
  "algorithms": ["RAGAS", "ARES", "RAGElo", "Lynx", "eRAG"],
  "key_contributions": [
    "Systematic literature review of 63 RAG evaluation papers",
    "Survey of 87 QA datasets across multiple domains"
  ]
}

Knowledge Graph:
(A directed graph with paper → fields → values, exported as PNG)

📚 Citation
If you use this code or the methods in your research, please cite the accompanying paper:

@article{harshavardhan2025sectionaware,
  title={Section-Aware Retrieval-Augmented Generation for Structured Knowledge Extraction from Scientific Articles},
  author={Harshavardhan, T and Dhinagar, A and Shajeena, J},
  journal={arXiv preprint arXiv:2504.20119v2},
  year={2025}
}

🤝 Contributing
Contributions are welcome! Please open an issue or submit a pull request for:

Support for additional PDF layouts

New knowledge fields

Performance optimisations

Integration with other LLMs

📄 License
This project is licensed under the MIT License – see the LICENSE file for details.

🙏 Acknowledgements
Qwen Team for the quantised LLM

Sentence‑Transformers for all‑MiniLM‑L6‑v2

FAISS for efficient similarity search

Gradio for the intuitive UI

📧 Contact
For questions or collaboration, please open an issue on GitHub or contact the authors via the email addresses in the research paper.

---

**Instructions to customise before pushing:**

1. Replace `https://github.com/yourusername/RAG-Knowledge-Extraction` with your actual GitHub repo URL (appears twice: in the git clone command and in the Colab badge).
2. If you want a **Colab badge**, replace the `url` parameter with your notebook's raw GitHub URL once it's uploaded. Example:  
   `https://colab.research.google.com/github/yourusername/RAG-Knowledge-Extraction/blob/main/Full_Pipeline_v8.ipynb`
3. (Optional) Add a **LICENSE** file (e.g., MIT) if you haven't already.
4. Ensure the notebook filename matches exactly: `Full_Pipeline_v8.ipynb` (remove the `(1)`).

This README will make your repository look professional, increase discoverability, and help other researchers reproduce and build upon your work.
