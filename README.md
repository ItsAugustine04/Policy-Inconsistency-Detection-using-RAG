# Policy Inconsistency Detection

A machine learning-powered system for detecting contradictions and inconsistencies in Indian policy documents (Acts, Bills, and Policy Reports). This tool uses semantic search, Natural Language Inference (NLI), and heuristic analysis to identify conflicting policy clauses within a large corpus of legal documents.

---

## 🎯 Features

- **Semantic Document Search**: Find relevant policy documents using FAISS-based similarity search
- **Contradiction Detection**: Identify policy inconsistencies using NLI models and heuristic pattern matching
- **Multi-Tab Interface**: 
  - 📄 Document Discovery
  - ✅ Single Claim Analysis
  - 📤 Batch Document Upload & Analysis
  - 🎬 Demo Mode with sample inconsistencies
- **PDF & Text Support**: Extract and analyze content from PDF files and plain text documents
- **Detailed Reporting**: Export comprehensive JSON reports with conflict analysis, sources, and confidence scores
- **Conflict Classification**: Categorize inconsistencies by type (direct, scope, temporal, indirect)
- **Interactive UI**: Built with Streamlit for easy exploration and configuration

---

## 🔍 How It Works

### Architecture Overview

```
Policy Documents (PDF/TXT)
         ↓
   [PDF Extraction]
         ↓
   [Text Chunking]
         ↓
   [Sentence Embeddings]
    (all-MiniLM-L6-v2)
         ↓
   [FAISS Index]
         ↓
┌────────────────────────────────┐
│  Query/Claim                   │
├────────────────────────────────┤
│  1. Semantic Retrieval (FAISS) │
│  2. Heuristic Scoring          │
│  3. NLI Analysis (Optional)    │
│  4. Conflict Classification    │
└────────────────────────────────┘
         ↓
    [Report Generation]
```

### Detection Pipeline

1. **Semantic Retrieval**: Uses FAISS to find the most similar policy clauses in the corpus based on sentence embeddings
2. **Heuristic Analysis**: Applies regex patterns to detect policy language (permissions, prohibitions, conditions)
3. **NLI Scoring**: Uses DeBERTa-based zero-shot text classification to detect contradictions
4. **Conflict Detection**: Combines heuristic and NLI scores to flag potential inconsistencies
5. **Classification**: Categorizes conflicts as:
   - **Direct**: Opposing polarity (permit vs. prohibit)
   - **Scope**: Unrestricted vs. conditional permissions
   - **Temporal**: Time-based conflicts
   - **Indirect**: Subtle or indirect conflicts

---

## 📦 Installation

### Prerequisites
- Python 3.8+
- pip or conda

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Policy_Inconsistency_Detection-main
   ```

2. **Create a virtual environment (optional but recommended)**
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install streamlit sentence-transformers faiss-cpu transformers torch pdfplumber nltk pandas numpy
   ```

4. **Generate the FAISS index**
   - Open `Gen_Datasets_Local.ipynb` in Jupyter or VS Code
   - Run all cells sequentially to:
     - Extract text from PDFs in `dataset/prs/`
     - Chunk the text into policy clauses
     - Generate sentence embeddings
     - Build and save the FAISS index (`faiss_index.bin`) and metadata (`faiss_metadata.json`)

5. **Launch the application**
   ```bash
   streamlit run app.py
   ```
   The app will open at `http://localhost:8501`

---

## 📂 Project Structure

```
Policy_Inconsistency_Detection-main/
├── app.py                           # Main Streamlit application
├── Gen_Datasets_Local.ipynb        # Notebook for generating FAISS index
├── faiss_index.bin                 # Serialized FAISS index (auto-generated)
├── faiss_metadata.json             # Document metadata & chunk mappings
├── dataset/
│   ├── prs/                        # Input folder: place PDF files here
│   ├── text/                       # Auto-generated: extracted text files
│   ├── acts/                       # Acts categorized by state
│   ├── bills/                      # National bills
│   └── policy/                     # Policy reports and documents
├── demo_pdfs/                      # Sample PDF files for testing
├── reports/                        # Auto-generated: analysis reports (JSON/CSV)
├── README.md                       # This file
└── .gitignore                      # Git ignore rules
```

---

## 🚀 Usage Guide

### Tab 1: Find Documents
Search for relevant policy documents by topic or clause content.

**Steps:**
1. Enter a search query (e.g., "online gaming prohibition")
2. Adjust similarity threshold and search depth in the sidebar
3. View matching documents and download them
4. Explore matching chunks within each document

### Tab 2: Check Claim
Analyze a single policy claim against the entire corpus.

**Steps:**
1. Paste a draft policy clause in the text area
2. Configure detection settings:
   - **Relevant chunks**: Number of similar clauses to retrieve (3-20)
   - **Contradiction threshold**: Confidence level for conflict detection (0.10-0.95)
   - **Use NLI model**: Enable/disable machine learning contradiction detection
3. Click "Check Claim"
4. Review flagged inconsistencies with detailed metrics
5. Download the JSON report

**Output includes:**
- Retrieval score (semantic similarity)
- NLI label and confidence score
- Heuristic conflict score
- Conflict type classification
- Source document and chunk reference

### Tab 3: Check Uploaded Document
Batch-analyze a draft policy document (PDF or TXT).

**Steps:**
1. Upload a PDF or TXT file containing multiple policy clauses
2. Set the number of clauses to check (1-20)
3. Click "Extract and Check Document"
4. Review extracted clauses and flagged inconsistencies
5. Download the batch analysis report

### Tab 4: Demo Inconsistencies
Explore pre-configured demo cases showing real policy conflicts.

**Demo Claims:**
- Online gaming services allowed without restriction → Conflicts with gaming restrictions
- Foreign contributions accepted freely → Conflicts with foreign funding prohibitions
- Coastal vessels operate without license → Conflicts with maritime regulations
- Private agencies conduct public exams → Conflicts with government oversight requirements

---

## 📊 Report Format

Generated JSON reports contain:

```json
{
  "created_at": "2026-04-12T16:00:00",
  "claims_checked": ["your policy clause"],
  "retrieved_candidates": 8,
  "conflicts_found": 3,
  "results": [
    {
      "claim": "Original claim text",
      "source_file": "Act1of2026CG.txt",
      "doc_type": "act",
      "retrieval_score": 0.723,
      "nli_label": "contradiction",
      "nli_score": 0.892,
      "heuristic_score": 0.55,
      "conflict": true,
      "conflict_type": "direct",
      "candidate_text": "Conflicting clause from corpus..."
    }
  ]
}
```

---

## ⚙️ Configuration

### Sidebar Settings

| Setting | Range | Default | Description |
|---------|-------|---------|-------------|
| Relevant chunks | 3-20 | 8 | Number of similar clauses to retrieve |
| Contradiction threshold | 0.10-0.95 | 0.50 | Minimum score to flag as conflict |
| Use NLI model | Toggle | ON | Enable ML-based contradiction detection |

### Text Processing Parameters (in `app.py`)

```python
MIN_CHARS = 70        # Minimum clause length
MAX_CHARS = 900       # Maximum clause length
```

---

## 🛠️ Key Technologies

| Technology | Purpose |
|-----------|---------|
| **Streamlit** | Interactive web UI |
| **FAISS** | Semantic similarity search (Meta AI) |
| **Sentence Transformers** | Generate document embeddings (all-MiniLM-L6-v2) |
| **Transformers** | NLI model (DeBERTa-v3-base) |
| **pdfplumber** | Extract text from PDF files |
| **NLTK** | Sentence tokenization |
| **Pandas & NumPy** | Data manipulation |

---

## 📈 Performance Metrics

- **Corpus**: 100+ policy documents (~15K+ indexed clauses)
- **Embedding Model**: all-MiniLM-L6-v2 (384-dim vectors)
- **NLI Model**: MoritzLaurer/deberta-v3-base-zeroshot-v1
- **FAISS Index Type**: Flat (exact nearest neighbor search)
- **Search Speed**: <100ms for semantic retrieval
- **NLI Inference**: ~500ms per claim (batch processing available)

---

## 📝 Dataset Preparation

To add new policy documents:

1. **Add PDFs to the corpus**:
   - Place PDF files in `dataset/prs/`
   - Run the notebook cells 3-7 in `Gen_Datasets_Local.ipynb` to extract and chunk

2. **Or add pre-extracted text**:
   - Place TXT files in `dataset/text/`
   - Update filenames with format: `[Document_Type]_[Identifier].txt`
   - Re-run notebook cells 9-10 to rebuild the index

3. **Rebuild the FAISS index**:
   - Run cells 12-14 in the notebook to regenerate embeddings and index
   - Ensure `faiss_index.bin` and `faiss_metadata.json` are updated

---

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| "Missing faiss_index.bin" error | Run all cells in `Gen_Datasets_Local.ipynb` first |
| Slow response times | Reduce "Relevant chunks" or disable NLI model |
| PDF extraction fails | Ensure PDFs are text-based (not scanned images) |
| Module not found errors | Run `pip install -r requirements.txt` or reinstall dependencies |
| CUDA errors | Use `faiss-cpu` instead of `faiss-gpu` |

---

## 🔐 Limitations & Considerations

- **Text-based PDFs only**: Scanned images require OCR preprocessing
- **English language**: Optimized for English policy documents
- **Context loss**: Clause chunking may miss cross-paragraph context
- **False positives**: Heuristics and NLI can flag unrelated policy areas
- **Computational cost**: NLI inference is resource-intensive for large batches

---

## 🚀 Future Enhancements

- [ ] Support for multiple languages
- [ ] OCR for scanned documents
- [ ] Batch processing API
- [ ] Custom NLI model fine-tuning on policy domain
- [ ] Interactive conflict resolution suggestions
- [ ] Policy alignment scoring
- [ ] Integration with legislative databases
- [ ] Performance optimization for large-scale deployment

---

## 📄 License

This project is provided as-is. Please refer to the LICENSE file if included.

---

## 👥 Contributing

Contributions are welcome! To improve the system:

1. Test on new policy documents
2. Report detected false positives/negatives
3. Suggest new conflict classification categories
4. Optimize embedding or search parameters

---

## 📧 Support & Feedback

For issues, questions, or suggestions, please open an issue in the repository.

---

## 📚 References

- [FAISS Documentation](https://github.com/facebookresearch/faiss)
- [Sentence Transformers](https://www.sbert.net/)
- [Hugging Face Transformers](https://huggingface.co/transformers/)
- [Streamlit Documentation](https://docs.streamlit.io/)
- [NLTK Documentation](https://www.nltk.org/)

---

**Last Updated**: 2026-06-12  
**Version**: 1.0