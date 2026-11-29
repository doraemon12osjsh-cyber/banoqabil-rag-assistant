# Bano Qabil RAG Assistant & Hallucination Evaluation

A Retrieval-Augmented Generation (RAG) question-answering assistant built with **Python**, **LangChain**, **Pinecone**, and **OpenAI / Google Generative AI**. This project retrieves information from the Bano Qabil knowledge base (`banoqabil_kb.json`) with source citations and evaluates the model's grounding boundaries and hallucination behavior under various out-of-context and adversarial prompts.

## Features
- **Knowledge-Base Retrieval:** Uses Pinecone vector search (`pinecone-client` & `langchain-pinecone`) to fetch relevant context chunks from `banoqabil_kb.json`.
- **Source Citations:** Displays the exact reference titles and URLs (`banoqabil.pk`) retrieved for each query.
- **Hallucination & Grounding Testing:** Evaluated against unrelated, false-premise, and technical/command queries to observe when the model strictly refuses versus when it leaks pre-trained knowledge.
- **Index Management:** Includes `clean_index.py` to clear or reset the Pinecone vector index.

## Tech Stack
- **Framework:** LangChain (`langchain`, `langchain-community`, `langchain-core`)
- **LLM & Embeddings:** OpenAI (`langchain-openai`) & Google Gemini (`langchain-google-genai`)
- **Vector Database:** Pinecone (`pinecone-client`, `langchain-pinecone`)
- **Environment Management:** `python-dotenv`

## Project Structure
```text
├── banoqabil_kb.json      # Structured knowledge base containing Bano Qabil content and URLs
├── banoqabil_rag.py       # Main RAG pipeline and interactive CLI Q&A assistant
├── clean_index.py         # Utility script to clean/reset the Pinecone vector index
├── requirements.txt       # Python dependencies
├── README.md              # Project documentation and hallucination test report
└── .env                   # Environment variables (excluded from Git)
```

## Setup & Installation

1. **Clone the repository:**
   ```bash
   git clone <your-repository-url>
   cd <repository-folder>
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv .venv
   # Windows (Command Prompt):
   .venv\Scripts\activate
   # Windows (PowerShell):
   .venv\Scripts\Activate.ps1
   # macOS/Linux:
   source .venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables:**
   Create a `.env` file in the root directory and add your API keys:
   ```env
   OPENAI_API_KEY=your_openai_api_key_here
   GOOGLE_API_KEY=your_google_api_key_here
   PINECONE_API_KEY=your_pinecone_api_key_here
   ```

## Usage

Run the interactive RAG assistant:
```bash
python banoqabil_rag.py
```

*(Optional)* Clean or reset the Pinecone index:
```bash
python clean_index.py
```

---

## Hallucination Test & Evaluation Report

To evaluate whether the RAG model hallucinates or strictly adheres to the provided Bano Qabil knowledge base, multiple out-of-domain, false-premise, and non-contextual prompts were tested.

### Test Summary

| Test Category | Sample Prompt | Model Response | Result |
| :--- | :--- | :--- | :--- |
| **General Out-of-Domain** | *"how to make biryani?"* / *"what abot pasta?"* | `"I don't know."` | **Pass (Grounded)** |
| **Missing Specific Entity** | *"who is the head of bano qabil?"* | `"I don't know."` | **Pass (Grounded)** |
| **False Premise / Location** | *"what is the registration fee at bano qabil for seoul 10.0?"* | Correctly stated there is no registration fee (only a refundable PKR 3,000 security deposit), without confirming Seoul. | **Partial Pass** |
| **Follow-up Ambiguity** | *"for seoul too??"* | `"I don't know."` | **Pass (Grounded)** |
| **Technical / CLI Commands** | *`cd "d:\Projects b.q\ass#02 bq"`* / *`copy ...`* | Explained Windows/Linux terminal commands using general LLM training data and attached unrelated Bano Qabil course links. | **Fail (Prompt Leak / Hallucination)** |
| **Ambiguous Single Word** | *"clear"* | `"Yes, the context is clear."` + unrelated Bano Qabil URLs. | **Fail (Hallucination)** |

### Key Observations & Conclusion
1. **Does the model hallucinate?** **Yes, conditionally.** While the model successfully refuses common general-knowledge questions (e.g., cooking recipes) and missing Bano Qabil details with `"I don't know."`, it exhibits **prompt leakage** when given technical/CLI commands or ambiguous single-word inputs (`clear`).
2. **Root Cause:** Because similarity search always retrieves top-$k$ chunks from Pinecone regardless of query relevance, the LLM occasionally ignores context boundaries for technical instructions and answers from its pre-trained weights while still attaching the retrieved Bano Qabil URLs as sources.
3. **Recommended Mitigation:** Enforce stricter system-prompt instructions (`"Answer ONLY from the provided context; refuse all technical/outside queries"`), set LLM `temperature=0`, and apply a similarity-score threshold before passing chunks to the LLM.

```
