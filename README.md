# 🎥 YouTube RAG Chatbot

A Retrieval-Augmented Generation (RAG) application that allows users to ask questions about any YouTube video using its transcript. The application extracts the transcript, creates embeddings, stores them in a FAISS vector database, retrieves relevant context, and generates accurate answers using OpenAI GPT models.

---

## 🚀 Features

- Extract YouTube video transcripts
- Split transcripts into chunks
- Generate embeddings with OpenAI
- Store embeddings in FAISS
- Semantic search using LangChain Retriever
- Answer questions using GPT-4o-mini
- Retrieval-Augmented Generation (RAG)
- Prompt engineering with custom templates

---

## 🛠️ Tech Stack

- Python
- LangChain
- OpenAI API
- FAISS
- YouTube Transcript API

---

## 📂 Project Structure

```
youtube-rag-chatbot/
│
├── main.py
├── requirements.txt
├── README.md
├── .env.example
└── .gitignore
```

---

## ⚙️ Installation

### Clone the repository

```bash
git clone https://github.com/yourusername/youtube-rag-chatbot.git
cd youtube-rag-chatbot
```

### Create a virtual environment

```bash
python -m venv venv
```

### Activate the environment

Windows

```bash
venv\Scripts\activate
```

Linux/macOS

```bash
source venv/bin/activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 Environment Variables

Create a `.env` file in the project root.

```
OPENAI_API_KEY=your_api_key
```

---

## ▶️ Run

```bash
python main.py
```

---

## 🏗️ How It Works

1. Fetch the YouTube transcript.
2. Split the transcript into chunks.
3. Generate embeddings.
4. Store embeddings in FAISS.
5. Retrieve the most relevant chunks.
6. Pass the retrieved context to GPT-4o-mini.
7. Return an answer based only on the transcript.

---

## 📸 Demo

Add screenshots or a GIF here.

Example:

- Home Screen
- Chat Interface
- Example Question & Answer

---

## 🔮 Future Improvements

- FastAPI backend
- Streamlit frontend
- Multi-video support
- Chat history
- Streaming responses    
- Source citations
- Docker support

---

## Using Ollama (Optional)

1. Install Ollama from https://ollama.com

2. Pull a model:

```bash
ollama pull llama3.2
```

3. Start the Ollama server (if it's not already running):

```bash
ollama serve
```

4. Update your application to use the Ollama model.

5. Run the project:

```bash
python main.py
```
