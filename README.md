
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
