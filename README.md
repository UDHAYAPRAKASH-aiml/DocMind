# DocMind
**DocMind - An Offline Retrieval-Augmented Generation Framework for Intelligent Document Question Answering**  
Mini Project, B.Tech Artificial Intelligence and Machine Learning, Saveetha Engineering College (Anna University).

A local-only, privacy-focused RAG (Retrieval-Augmented Generation) assistant that enables secure interaction with documents using Streamlit, Ollama, and FAISS.

## About
DocMind is designed to provide a secure and efficient way to query and interact with various document formats completely offline. By leveraging the power of local LLMs via Ollama and efficient vector search with FAISS, it ensures that your sensitive data never leaves your machine. Users can upload PDFs, DOCX, or TXT files and ask questions to get accurate, context-aware responses, making it an ideal tool for researchers, students, and professionals handling private documents.

## Features
- **Local Execution**: Runs entirely on your local machine with no external API calls, ensuring maximum privacy.
- **Document Support**: Seamlessly processes PDF, DOCX, and TXT files.
- **Context-Aware Answers**: Uses RAG (Retrieval-Augmented Generation) to provide accurate answers based on document content.
- **Source Citations**: Every response includes references to the specific source documents and text chunks.
- **Strict Mode**: Toggleable option to force the AI to answer *only* based on the provided documents.
- **Persistent Storage**: Vector embeddings are saved locally, so you don't have to re-process documents every time.

## Requirements
To run this project, you need the following:

- **Python 3.10+** installed on your system.  
- **Ollama**: You must have [Ollama](https://ollama.com/) installed and running.  
- **LLM Model**: Pull the required model using the command: `ollama pull qwen2.5`  
- **Python Dependencies**:  
    - `streamlit`
    - `ollama`
    - `faiss-cpu`
    - `sentence-transformers`
    - `langchain-text-splitters`
    - `pypdf`
    - `python-docx`

## Project Structure
```
mini-project/
├── code/
│   ├── app.py            # Streamlit user interface
│   ├── rag_engine.py     # ingestion, FAISS search and Ollama generation
│   └── requirements.txt  # Python dependencies
├── img/                  # architecture diagram and output screenshots
├── LICENSE.txt
└── README.md
```

## How to Run
1. Install [Ollama](https://ollama.com/) and download the model: `ollama pull qwen2.5`
2. Create a virtual environment and install the libraries:
   ```
   cd code
   pip install -r requirements.txt
   ```
3. Start the application: `streamlit run app.py`
4. Upload a PDF, DOCX or TXT file in the sidebar, click **Process Document**, then ask questions. Switch **Strict RAG Mode** off to get ideas and insights beyond the document text.

The vector index and metadata are saved in a `storage/` folder and uploaded files in `data/uploads/`; both are created on first run.

## System Architecture
<img src="img/system-architecture.png" alt="System architecture" width="806">

## Output
<!--Embed the Output picture at respective places as shown below as shown below-->

### Output 1 - Home Page
<img src="img/home-page.png" alt="Home page" width="800">

### Output 2 - Document only Answer
<img src="img/strict-qa.png" alt="Strict Q&A mode" width="800">

### Output 3 - Idea generation + Document Analysis
<img src="img/idea-generation.png" alt="Idea generation mode" width="800">

## Results
### Performance Results  
**Accuracy**  
- Responses were highly relevant to the uploaded documents.
- Hallucinations were minimized due to RAG architecture.

**Efficiency**  
- Fast similarity search using FAISS.
- Low latency response generation on local machines.

**Scalability**  
- Successfully handled multiple documents.
- Performance scaled with available hardware resources.

**Privacy**  
- All data remained on the local system.
- No external data transmission.

## References
[1]     K. Suryavanshi, N. Thikekar, R. Pawar and S. Ashtekar, "Implementation of RAG Based Question-Answering Application," 2025 International Conference on Data Science and Business Systems (ICDSBS), Chennai, India, 2025. 

[2]       V. Kamra, L. Gupta, D. Arora and A. K. Yadav, "Enhancing Document Retrieval Using AI and Graph-Based RAG Techniques," 2024 5th International Conference on Communication, Computing & Industry 6.0 (C2I6), Bengaluru, India, 2024.

[3]       S. Vakayil, D. S. Juliet, A. J and S. Vakayil, "RAG-Based LLM Chatbot Using Llama-2," 2024 7th International Conference on Devices, Circuits and Systems (ICDCS), Coimbatore, India, 2024. 

[4]	P. Joshi, A. Gupta, P. Kumar and M. Sisodia, "Robust Multi Model RAG Pipeline For Documents Containing Text, Table & Images," 2024 3rd International Conference on Applied Artificial Intelligence and Computing (ICAAIC), Salem, India, 2024.

[5]	B. Saha, U. Saha and M. Zubair Malik, "QuIM-RAG: Advancing Retrieval-Augmented Generation With Inverted Question Matching for Enhanced QA Performance," in IEEE Access, vol. 12.

[6]	K. Sawarkar, A. Mangal and S. R. Solanki, "Blended RAG: Improving RAG (Retriever-Augmented Generation) Accuracy with Semantic Search and Hybrid Query-Based Retrievers," 2024 IEEE 7th International Conference on Multimedia Information Processing and Retrieval (MIPR), San Jose, CA, USA.

[7]	Tufino, Eugenio. “NotebookLM: An LLM with RAG for active learning and collaborative tutoring.” 

[8]	R. Patil, A. Nikam, T. Lichade, R. Patel, D. Maheshwari and A. Rajguru, "Intelligent PDF Query System for Document Analysis," 2025 International Conference on Cognitive Computing in Engineering, Communications, Sciences and Biomedical Health Informatics (IC3ECSBHI), Greater Noida, India, 2025.

[9]	V. Perov and V. Golovkov, "Ethics Documents in the Field of AI. Concepts, Achievements and Problems," 2024 IEEE Ural-Siberian Conference on Biomedical Engineering, Radioelectronics and Information Technology (USBEREIT), Yekaterinburg, Russian Federation, 2024

[10]	R. K, P. Gupta, G. Suthar, K. S. Sidhu, R. Sarkar and P. Satyanarayana, "Natural Language Processing for AI-Powered Legal Document Analysis," 2025 International Conference on Computing Technologies & Data Communication (ICCTDC), HASSAN, India, 2025

[11]	A. Ramprasad and P. Sivakumar, "Context-Aware Summarization for PDF Documents using Large Language Models," 2024 International Conference on Expert Clouds and Applications (ICOECA), Bengaluru, India, 2024
