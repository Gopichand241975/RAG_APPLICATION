# AI-Powered RAG Application using .NET

## About the Project

This project is an AI-powered Retrieval-Augmented Generation (RAG) application developed using ASP.NET Core Web API and OpenAI.

The main goal is to allow users to upload documents and ask questions based on their content. The application retrieves relevant information from uploaded documents and uses AI to generate accurate, context-aware answers.

## Technologies Used

- C# 
- ASP.NET Core Web API
- .NET 10
- OpenAI API
- Microsoft Semantic Kernel
- PostgreSQL
- pgvector
- Entity Framework Core
- React / Angular (Frontend)

## Key Features

- Upload PDF and Word documents.
- Extract text from documents.
- Split documents into smaller chunks.
- Generate AI embeddings.
- Store embeddings in a vector database.
- Search relevant information using semantic search.
- Ask questions using natural language.
- Generate AI-powered answers based on document content.
- Display relevant document references.

## How It Works

1. Upload documents to the application.
2. Extract text from uploaded documents.
3. Split the extracted text into smaller chunks.
4. Generate embeddings for each chunk.
5. Store embeddings in the vector database.
6. Ask questions through the chat interface.
7. Retrieve relevant document chunks.
8. Send retrieved context to the AI model.
9. Generate and display the final answer.

## Project Architecture

```text
RagApplication
│
├── Rag.API
├── Rag.Application
├── Rag.Domain
├── Rag.Infrastructure
└── Rag.Tests
```

## Getting Started

### Prerequisites

- .NET 10 SDK
- Visual Studio 2022 or VS Code
- PostgreSQL
- OpenAI API Key

### Run the Application

```bash
git clone YOUR_REPOSITORY_URL

cd RagApplication

dotnet restore

dotnet run --project Rag.API
```

## Future Enhancements

- Chat history management.
- User authentication and authorization.
- Support for Excel and PowerPoint files.
- Hybrid search.
- Document-level access control.
- Azure deployment.

## Project Goal

To build a scalable and intelligent AI-based document assistant using modern .NET technologies and Retrieval-Augmented Generation (RAG).

## Author

Your Name

---

⭐ If you find this project useful, don't forget to star the repository!
