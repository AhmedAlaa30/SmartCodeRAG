# SmartCodeRAG – Semantic Retrieval-Augmented Coding Assistant

## 📌 Overview
**SmartCodeRAG** is an AI-powered coding assistant that leverages **Retrieval-Augmented Generation (RAG)** to provide high-quality, context-aware code generation and explanations.

It integrates:
- **Intent classification** with Hugging Face Transformers
- **Semantic search** using SentenceTransformers embeddings
- **Context retrieval** from an internal example bank
- **Code generation & explanation** using DeepSeek-Coder LLM
- **Interactive interface** powered by Gradio

## 📂 Features
- Automatic intent classification (generate, explain, unknown)
- Embedding-based semantic search for context retrieval
- Modular workflow management with **LangGraph**
- AI-powered code generation and explanation
- Web-based interactive interface

## ⚙️ Requirements
Python 3.8+ recommended.

Install dependencies:
```bash
pip install -r requirements.txt
```

## 🚀 Usage
1. Clone this repository:
```bash
git clone https://github.com/AhmedAlaa30/SmartCodeRAG.git
cd SmartCodeRAG
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Open and run the Jupyter Notebook:
```bash
jupyter notebook SmartCodeRAG.ipynb
```

## 🛠️ Tools & Libraries
- Python
- LangGraph
- Hugging Face Transformers
- SentenceTransformers
- PyTorch
- Gradio

## 📜 License
MIT License
