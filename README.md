# Telecom RAG Assistant – Learning Project

## About This Project

This project is a hands-on implementation of Retrieval-Augmented Generation (RAG), created as part of my Agentic AI learning journey.

I explored how Vector Databases and RAG work together to build an AI-powered question-answering system using a telecom technical reference document.

The implementation follows concepts learned through online tutorials and practical experimentation.

## Learning Objectives

Through this project, I explored:

- Fundamentals of Vector Databases.
- Understanding embeddings and semantic similarity.
- Storing and retrieving documents using ChromaDB.
- Understanding Retrieval-Augmented Generation (RAG).
- Loading and splitting PDF documents into chunks.
- Generating embeddings using HuggingFace.
- Connecting retrieved context with an LLM using LangChain.
- Building a document-based question-answering assistant.

## Technologies Used

- Python
- LangChain
- ChromaDB
- HuggingFace Sentence Transformers
- Groq API
- PDF Document Loader
- Jupyter Notebook

## Project Workflow

1. Load a telecom technical reference PDF.
2. Extract text from the PDF.
3. Split the extracted text into smaller chunks.
4. Generate embeddings for each chunk.
5. Store embeddings in ChromaDB.
6. Retrieve relevant chunks based on the user's question.
7. Pass the retrieved context to an LLM.
8. Generate an answer based on the provided document.

## Project Structure

- `notebooks/vector_db_basics.ipynb` – Exploring ChromaDB and similarity search.
- `notebooks/rag_demo.ipynb` – Step-by-step RAG implementation.
- `documents/` – Reference document.

## Example Questions

- What is the difference between 4G and 5G?
- How do I troubleshoot SIM card issues?
- What is VoLTE?
- How does international roaming work?
- What is SIM swap fraud?

## Sample 
<img width="551" height="378" alt="image" src="https://github.com/user-attachments/assets/9bf65d67-e7b1-4f42-b36e-ec3b5c54f2d6" />


## Key Learning Outcome

This project helped me understand how RAG connects an LLM with external documents and how vector databases help retrieve relevant information before generating answers.

## Project Status

Completed as a beginner-level learning and experimentation project. Further improvements and experiments are planned.

## Acknowledgement

Learning concepts and implementation were inspired by an online educational tutorial. This repository documents my hands-on learning and experimentation.
