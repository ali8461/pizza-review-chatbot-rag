# 🍕 Pizza Restaurant Review Chatbot (RAG)

This project is an AI-powered Q&A chatbot that answers questions about a pizza restaurant by analyzing customer reviews. It uses a local large language model (LLM) via **Ollama**, vector search via **Chroma**, and prompt orchestration via **LangChain**.

---

## ✨ Features

- Ask natural-language questions about a pizza restaurant
- Retrieves the most relevant reviews using vector similarity
- Answers based on actual customer feedback
- Fully local — no internet or cloud APIs required
- Modular design for easy extension or retraining

---

## 🧰 Tech Stack

| Component        | Library/Tool           | Purpose                                 |
|------------------|------------------------|-----------------------------------------|
| Language Model   | `llama3.2` (via Ollama) | Answer user questions                   |
| Embedding Model  | `mxbai-embed-large`    | Convert reviews and queries to vectors  |
| Vector Store     | Chroma                 | Store and retrieve reviews by similarity|
| Framework        | LangChain              | Prompt chaining and data flow           |
| Data Handling    | pandas                 | Load and process review data            |

---

## 📁 Project Structure

```
pizza-review-chatbot-rag/
├── chrome_langchain_db/            # Chroma vector DB files
│   └── chroma.sqlite3
├── __pycache__/                    # Python cache
├── main.py                         # User interface & model interaction
├── vector.py                       # Vector DB creation & retrieval logic
├── realistic_restaurant_reviews.csv  # Dataset of reviews
├── requirements.txt                # Python dependencies
└── README.md                       # Project documentation
```

---

## 🛠️ Installation

1. **Install Ollama** if you haven’t already:  
   https://ollama.com

2. **Install required Python packages**:

```bash
pip install -r requirements.txt
```

3. **Download models via Ollama**:

```bash
ollama run llama3:latest
ollama run mxbai-embed-large
```

4. **Place your review data** in the file:  
   `realistic_restaurant_reviews.csv`  
   (Must include columns: `Title`, `Review`, `Rating`, `Date`)

---

## 🚀 Usage

Run the chatbot:

```bash
python main.py
```

Then type in any question, like:

> “What do people say about the crust?”

To exit, type:

```
q
```

---

## 🔍 How It Works

1. `vector.py` loads your review CSV and creates document embeddings using `mxbai-embed-large`.
2. These are stored in a local **Chroma** vector database.
3. `main.py`:
   - Prompts the user for a question
   - Uses the **retriever** to find relevant reviews
   - Passes both the question and retrieved content into `llama3.2`
   - Displays the generated answer

---

## 🔧 Customization

- **Change Prompt Behavior**: Edit the `template` string in `main.py`
- **Use a Different LLM**: Change the `OllamaLLM(model="llama3.2")` line
- **Tune Retrieval**: Modify `search_kwargs={"k": 5}` in `vector.py`

---

## ❓ Example Questions

- What do customers say about the service?
- Are the pizza sizes good value?
- How is the atmosphere of the place?
- Do they have gluten-free options?

---

## 📦 Requirements

```
langchain
langchain-ollama
langchain-chroma
pandas
```
