# Context-Engg-vector-Database
# AI Employee Knowledge Explorer
### Context Engineering, Semantic Search & Vector Databases

## 📌 Project Overview

The **AI Employee Knowledge Explorer** is a document retrieval system designed to help employees find relevant company policies and information using natural language queries.

In a fictional company called **Northstar Systems**, employee information is distributed across multiple departments, including HR, IT, Benefits, Finance, Onboarding, and Security.

Employees may ask questions using different words than those used in official documents. This project explores how traditional keyword-based search and modern semantic search can retrieve relevant information efficiently.

The project focuses on building a retrieval pipeline that finds relevant documents, preserves source information, and prepares context for potential LLM-based responses.

## 🎯 Project Objectives

- Build a searchable employee knowledge base.
- Implement keyword-based retrieval using TF-IDF.
- Generate dense embeddings using Sentence Transformers.
- Perform semantic search using FAISS.
- Organize documents and chunks using LlamaIndex.
- Store and retrieve embeddings using ChromaDB.
- Apply metadata filtering and update document records.
- Compare lexical and semantic retrieval techniques.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| NumPy | Numerical operations |
| Pandas | Data handling |
| Scikit-learn | TF-IDF and cosine similarity |
| Sentence Transformers | Text embeddings |
| FAISS | Vector similarity search |
| LlamaIndex | Document and node management |
| ChromaDB | Persistent vector storage |
| Google Colab | Development environment |

## 🧠 Project Workflow

### 1. Knowledge Base Preparation
- Load six fictional employee policy documents.
- Extract document text.
- Assign stable IDs and department metadata.

### 2. TF-IDF-Based Retrieval
- Convert documents into TF-IDF representations.
- Calculate cosine similarity.
- Rank documents based on keyword relevance.

### 3. Semantic Search with FAISS
- Generate dense embeddings using `BAAI/bge-small-en-v1.5`.
- Normalize embedding vectors.
- Create a FAISS `IndexFlatIP` index.
- Use stable IDs to retrieve original documents.
- Perform semantic similarity searches.

### 4. Document Processing with LlamaIndex
- Convert structured records into LlamaIndex Documents.
- Split documents into smaller Nodes.
- Preserve source and category metadata.
- Build an ingestion pipeline.

### 5. Vector Storage with ChromaDB
- Store document Nodes and embeddings.
- Use persistent vector storage.
- Perform semantic searches.
- Apply department-based metadata filters.
- Update document metadata without recreating records.

### 6. Retrieval Evaluation
- Compare TF-IDF, FAISS, and ChromaDB results.
- Evaluate retrieval relevance.
- Understand the limitations of different retrieval methods.
- Examine unsupported questions and retrieval quality.

## 📂 Knowledge Base Documents

The project uses six fictional employee policy documents:

| Document | Department |
|---|---|
| hr_leave_policy.txt | HR |
| it_device_support.txt | IT |
| benefits_and_wellbeing.txt | Benefits |
| finance_expense_reimbursement.txt | Finance |
| people_onboarding.txt | Onboarding |
| security_data_protection.txt | Security |

## ⚙️ Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/your-username/your-repository-name.git
```

**2. Install the required libraries**

```bash
pip install -U scikit-learn sentence-transformers faiss-cpu chromadb llama-index-core pandas numpy
```

**3. Open the notebook**

Open `Context_Engineering_and_Vector_Databases.ipynb` using Google Colab.

**4. Upload the knowledge base**

Download the supplied dataset:

[Northstar Employee Knowledge Base](https://drive.google.com/file/d/13QUv3jdmur6Cjvff9IQZm3BXtnDYFYoz/view)

Upload the ZIP file when prompted by the notebook.

**5. Execute the notebook**

Run the notebook cells sequentially to build the retrieval pipeline and perform the evaluation.

## 📊 Key Learning Outcomes

Through this project, I explored:

- Context engineering and retrieval relevance.
- Difference between lexical and semantic search.
- Text embeddings and vector normalization.
- Cosine similarity and inner-product search.
- FAISS indexing and stable document IDs.
- Document chunking and LlamaIndex Nodes.
- Persistent vector databases using ChromaDB.
- Metadata filtering and record updates.
- Retrieval evaluation and context management.

## 🔮 Future Improvements

- Integrate an LLM for grounded question answering.
- Develop a user-friendly chatbot interface.
- Implement hybrid search combining BM25 and vector retrieval.
- Add reranking to improve retrieval relevance.
- Introduce access-control-based retrieval.
- Improve handling of unsupported questions.

## 👨‍💻 Author

Mradul Yadav

Aspiring Data Scientist | Python | Machine Learning | NLP | Generative AI

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.

**Note:** This is an educational project built using a fictional employee knowledge base. The focus is on retrieval, document processing, and vector database concepts rather than production deployment.
