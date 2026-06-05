# 🎬 YouTube Video Chatbot — RAG-Powered Q&A

> Chat with any YouTube video! Ask questions and get answers grounded in the video's transcript using a full RAG pipeline.

---

## 🚀 Overview

This project builds a **conversational AI chatbot** that lets users ask questions about any YouTube video. It fetches the video transcript, indexes it using vector embeddings, and uses an LLM to answer questions — all grounded in the actual video content.

Built and deployed on **Google Colab** for accessible experimentation.

---

## 🛠️ Tech Stack

| Component | Tool |
|---|---|
| Transcript Fetching | `youtube-transcript-api` |
| LLM | Groq |
| Embeddings | HuggingFace Sentence Transformers |
| Vector Store | FAISS |
| Text Splitting | RecursiveCharacterTextSplitter |
| Chain Orchestration | LangChain (`RunnableParallel`) |
| Output Parsing | `StrOutputParser` |
| Environment | Google Colab |

---

## 🧠 How It Works

```
User provides YouTube video URL
        ↓
Transcript fetched via YouTubeTranscriptAPI
        ↓
Transcript split into overlapping chunks
        ↓
Chunks embedded & stored in FAISS index
        ↓
User types a question
        ↓
RunnableParallel: context retrieved + question passed simultaneously
        ↓
Groq LLM generates answer → StrOutputParser formats output
```

---

## 🤖 Development Approach

**All code engineered using AI as a thinking partner** — problem defined, architected, and debugged by me. No tutorials followed.

---

## 💡 Key Technical Highlights

- Used **`RunnableParallel`** for efficient parallel chain execution — context retrieval and question formatting happen simultaneously
- **`StrOutputParser`** for clean, structured LLM output
- Handles videos with no manual captions by using auto-generated transcripts

---

## ⚙️ Setup & Run (Colab)

```python
# Install dependencies
!pip install langchain langchain-groq faiss-cpu youtube-transcript-api sentence-transformers

# Set API key
import os
os.environ["GROQ_API_KEY"] = "your_key_here"

# Run the notebook cells in order
```

---

## 📁 Project Structure

```
youtube-chatbot-rag/
│
├── youtube_chatbot.ipynb   # Main Colab notebook
├── requirements.txt
└── README.md
```

---

## 🔮 Future Improvements

- [ ] Add Streamlit web interface
- [ ] Support playlist-level Q&A (multiple videos)
- [ ] Add chat memory for follow-up questions
- [ ] Timestamp-aware answers ("this was discussed at 4:32")

---

## 👩‍💻 Author

**Hafsa** — MPhil Data Science | NLP & AI Engineer  
🔗 [LinkedIn](https://linkedin.com/in/hafsa904) | 🐙 [GitHub](https://github.com/hafsa3368)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/https://colab.research.google.com/drive/1XbbZpmUC84eTeDpbkN_35GLjMnCJgY3a)
