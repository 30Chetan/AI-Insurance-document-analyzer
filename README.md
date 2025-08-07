# 🧠 AI Insurance Analyzer

A FastAPI-based web API that allows users to upload health insurance policy documents (PDF, DOCX, EML) and ask natural language questions about them, such as waiting periods, exclusions, or coverage eligibility. Built using LangChain, OpenAI API, and FAISS for document indexing and retrieval.

---

## 🚀 Features

- Upload and analyze insurance documents via API
- Ask queries like:
  - “Is liver surgery covered?”
  - “What’s the waiting period for cataract?”
- Supports PDF, DOCX, and EML file formats
- Powered by OpenAI (Azure deployment compatible)
- Deployable via Render

---

## 🧪 Example Usage

**POST** `/analyze`

**Form Data:**
- `query`: Natural language query (e.g., "waiting period for hernia")
- `file`: Insurance document (PDF, DOCX, or EML)

**Response:**
```json
{
  "answer": "The waiting period for hernia surgery is 24 months."
}
