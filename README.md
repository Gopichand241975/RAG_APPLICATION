AI-Powered RAG Application using .NET
An enterprise-grade Retrieval-Augmented Generation (RAG) application built using ASP.NET Core Web API, OpenAI, and Vector Database technology.

This project enables users to upload documents, ask questions using natural language, and receive intelligent, context-aware answers generated from their own documents using Large Language Models (LLMs)

📌 Project Overview

Traditional AI chatbots generate responses based on their pre-trained knowledge. However, they may not know your organization's private documents, internal information, or latest business data.

This application solves that problem using Retrieval-Augmented Generation (RAG).

RAG combines document retrieval with generative AI to provide accurate, relevant, and context-aware responses based on uploaded knowledge sources.

🎯 Key Objectives

Build an intelligent AI-powered document assistant.

Enable users to interact with documents using natural language.

Retrieve relevant information using semantic search.

Generate answers using OpenAI models.

Provide references and citations for generated answers.

Create a scalable and maintainable .NET architecture.


Technology Stack

Component

Technology

Backend

ASP.NET Core Web API

Framework

.NET 10

Architecture

Clean Architecture

Frontend

React / Angular

AI Model

OpenAI GPT

Embedding Model

OpenAI Embeddings

AI Orchestration

Microsoft Semantic Kernel

Relational Database

PostgreSQL

Vector Database

PostgreSQL + pgvector

Authentication

JWT Authentication

Document Processing

PdfPig / Open XML

Logging

Serilog

Deployment

Docker / Azure

🧠 What is RAG?

RAG stands for Retrieval-Augmented Generation.

It is an AI architecture that retrieves relevant information from external knowledge sources before generating a response using an LLM.

How RAG Works

             USER
               |
               v
       Upload Documents
               |
               v
       Extract Document Text
               |
               v
         Text Chunking
               |
               v
       Generate Embeddings
               |
               v
       Store in Vector DB
               |
               |
          USER QUESTION
               |
               v
       Generate Query Vector
               |
               v
        Semantic Search
               |
               v
      Retrieve Relevant Chunks
               |
               v
       Send Context to LLM
               |
               v
        Generate Answer
               |
               v
        Return Response
               |
               v
              USER

✨ Main Features

1. Document Management

Upload PDF documents.

Upload Word documents.

Upload text files.

Extract text from uploaded documents.

Split large documents into smaller chunks.

Generate embeddings for each chunk.

Store document information and vectors.

2. AI-Powered Chat

Ask questions about uploaded documents.

Understand natural language queries.

Retrieve relevant document information.

Generate contextual responses.

Display source document references.

Reduce hallucinations using retrieved context.

3. Semantic Search

Convert text into vector embeddings.

Perform similarity searches.

Retrieve relevant document chunks.

Find information even when exact keywords are not used.

4. User Authentication

User registration.

Secure login.

JWT-based authentication.

Role-based access control.

5. Chat History

Create conversations.

Store previous questions and answers.

Retrieve previous conversations.

Continue existing conversations.

6. Administration

Manage users.

Manage uploaded documents.

Monitor AI usage.

Track application activity.

📂 Solution Architecture

The application follows Clean Architecture principles to maintain separation of concerns, scalability, and maintainability.

RagApplication/
│
├── Rag.API/
│   ├── Controllers/
│   ├── Middleware/
│   ├── Extensions/
│   └── Program.cs
│
├── Rag.Application/
│   ├── Interfaces/
│   ├── Services/
│   ├── DTOs/
│   ├── Features/
│   └── Validators/
│
├── Rag.Domain/
│   ├── Entities/
│   ├── Enums/
│   └── Common/
│
├── Rag.Infrastructure/
│   ├── Data/
│   ├── Repositories/
│   ├── AI/
│   ├── VectorStore/
│   ├── DocumentProcessing/
│   └── DependencyInjection/
│
├── Rag.Tests/
│
├── docker-compose.yml
├── README.md
└── .gitignore

⚙️ RAG Processing Pipeline
Document Ingestion Pipeline

User uploads a document.

Backend validates the document.

Text is extracted from the document.

Extracted text is divided into chunks.

Each chunk is converted into an embedding.

Embeddings are stored in PostgreSQL using pgvector.

Document metadata and processing status are saved.

Question Answering Pipeline

User submits a question.

The question is converted into an embedding.

Vector database performs similarity search.

Relevant document chunks are retrieved.

Retrieved content is added to the LLM prompt.

OpenAI generates an answer using the retrieved context.

The API returns the answer and source references.

🛠️ Prerequisites

Install the following tools before running the application:

.NET 10 SDK

Visual Studio 2022 / Visual Studio Code

PostgreSQL

pgvector extension

OpenAI API key

Git

Docker (optional)

🚀 Getting Started

Step 1: Clone the Repository

git clone https://github.com/YOUR_USERNAME/RagApplication.git

cd RagApplication

Step 2: Configure the Database

Create a PostgreSQL database:

CREATE DATABASE RagDatabase;

Enable the pgvector extension:

CREATE EXTENSION IF NOT EXISTS vector;

Step 3: Configure Application Settings

Update appsettings.json:

{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=5432;Database=RagDatabase;Username=postgres;Password=YOUR_PASSWORD"
  },
  "OpenAI": {
    "ApiKey": "YOUR_OPENAI_API_KEY",
    "ChatModel": "YOUR_CHAT_MODEL",
    "EmbeddingModel": "YOUR_EMBEDDING_MODEL"
  }
}

Important: Never commit API keys or database passwords to GitHub. Use .NET User Secrets or environment variables.

Step 4: Restore Dependencies

dotnet restore

Step 5: Apply Database Migrations

dotnet ef database update --project Rag.Infrastructure --startup-project Rag.API

Step 6: Run the Application

dotnet run --project Rag.API

Step 7: Access Swagger

Open your browser:

https://localhost:YOUR_PORT/swagger

🔌 Planned API Endpoints

Method

Endpoint

Description

POST

/api/auth/register

Register user

POST

/api/auth/login

Login

POST

/api/documents/upload

Upload document

GET

/api/documents

Get documents

GET

/api/documents/{id}

Get document details

DELETE

/api/documents/{id}

Delete document

POST

/api/chat/ask

Ask AI question

GET

/api/chat/history

Get chat history

GET

/api/chat/{id}

Get conversation

These are proposed endpoints; actual routes will be finalized during implementation.

🔐 Security Considerations

JWT-based authentication.

Role-based authorization.

Secure API key management.

File type and file size validation.

Document access isolation between users.

Input validation and sanitization.

Protection against prompt injection.

Secure logging without exposing sensitive information.

📈 Future Enhancements

Support Excel and PowerPoint documents.

Website content ingestion.

Multi-tenant RAG architecture.

Hybrid search (Keyword + Vector Search).

Reranking for better retrieval accuracy.

Streaming AI responses.

Conversation memory.

Document-level permissions.

RAG evaluation and monitoring.

Azure deployment.

Support for multiple LLM providers.

🎯 Project Goals

This project aims to demonstrate how modern AI capabilities can be integrated into enterprise applications using the .NET ecosystem.

It focuses on:

Real-world RAG implementation.

Clean Architecture.

Scalable backend development.

Vector database integration.

AI-powered document search.

Secure enterprise application design.

🤝 Contributing

Contributions, suggestions, and improvements are welcome.

Fork the repository.

Create a feature branch.

Commit your changes.

Push the branch.

Submit a Pull Request.

📄 License

This project is licensed under the MIT License.

👨‍💻 Author

Developer: YOUR_NAME

Project: AI-Powered RAG Application using .NET

Technology: ASP.NET Core | OpenAI | PostgreSQL | pgvector

⭐ If you find this project useful, consider giving it a star!
