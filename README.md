This project is an interactive command-line chatbot that enables users to chat with a PDF document using Retrieval-Augmented Generation (RAG). It retrieves relevant chunks from the document using semantic similarity search and generates meaningful answers using either FLAN-T5 or Google Gemini models.

Features :

Load PDF files and convert them into small text chunks, 
Create semantic embeddings and store them using FAISS, 
Retrieve most relevant text segments based on user query, 
Two answer generation models:, 
FLAN-T5 (free & open-source), 
Gemini Flash, 
Interactive terminal chat mode (exit to quit)

Library	used :

langchain	- Text processing & RAG pipeline, 
faiss-cpu	- Vector similarity search, 
sentence-transformers	- Embedding model, 
transformers	- FLAN-T5 text generation, 
pypdf	- PDF loading, 
google-generativeai	- Gemini model, 
RecursiveCharacterTextSplitter	- Smart document chunking
