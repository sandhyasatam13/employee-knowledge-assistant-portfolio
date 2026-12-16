# Employee Knowledge Assistant

An AI-powered employee knowledge assistant built using **C#, ASP.NET Core Web API, document embeddings, semantic similarity search, and Anthropic Claude**.

The application demonstrates a Retrieval-Augmented Generation (RAG) workflow that retrieves relevant employee knowledge and uses an LLM to generate context-aware answers.

## Project Overview

Employees often need to search through organizational information to find answers to questions about HR policies, leave procedures, and internal processes.

The Employee Knowledge Assistant explores how AI and semantic search can simplify this experience by allowing users to ask questions in natural language.

## Architecture

```mermaid
flowchart TD
    A[User Question] --> B[ASP.NET Core Minimal API]
    B --> C[ChatService]
    C --> D[EmbeddingService]
    D --> E[SearchService]
    E --> F[Cosine Similarity Search]
    F --> G[Top 2 Document Chunks]
    G --> H[ClaudeService]
    H --> I[Anthropic Claude API]
    I --> J[Context-Aware Answer]
```

## Technology Stack

| Area | Technology |
|---|---|
| Programming Language | C# |
| Framework | .NET 10 |
| Backend | ASP.NET Core Web API |
| API Architecture | Minimal APIs |
| Dependency Injection | Built-in .NET DI |
| AI Integration | Anthropic Claude API |
| LLM | Claude Sonnet 4.6 (configured model) |
| Similarity Algorithm | Cosine Similarity |
| Embedding Representation | Float vectors (prototype implementation) |
| API Documentation | OpenAPI |
| Version Control | Git and GitHub |

## Key Features

- Natural-language question and answer API.
- Separation of responsibilities using service interfaces.
- Embedding generation workflow.
- Document similarity calculation using cosine similarity.
- Retrieval of the top two relevant document chunks.
- Claude API integration for context-aware answer generation.
- Context-grounded prompting to reduce unsupported answers.
- API validation and dependency injection.

## Source Code

The implementation repository is maintained privately. This public portfolio provides an overview of the architecture, technologies and project capabilities.

## Author

.NET Full Stack Technical Lead | C# | ASP.NET Core | Angular | Azure | AI Engineering
