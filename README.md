# 🤖 FutureTech Academy – Customer Service AI Agent

## 📌 Project Overview

An AI-powered customer service chatbot developed as an AI Automation course project to automate customer support for FutureTech Academy through Telegram.

The system uses Retrieval-Augmented Generation (RAG) to provide relevant, knowledge-based responses to customer inquiries.

## 🎯 Project Objectives

- Automate repetitive customer inquiries.
- Provide course and pricing information.
- Answer questions about branch locations.
- Explain academy policies and FAQs.
- Reduce AI hallucinations using RAG.
- Maintain conversation context.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow Automation |
| Google Gemini | Large Language Model |
| Ollama | Local Embedding Model Runtime |
| BGE-M3 | Text Embeddings |
| Supabase | Database and Vector Store |
| Telegram Bot API | Customer Interface |
| JavaScript | Data Preparation |
| RAG | Knowledge Retrieval |

## ⚙️ System Architecture

### Workflow 1: Knowledge Base Ingestion

```mermaid
graph TD
    A[Manual Trigger] --> B[Courses Pricing]
    A --> C[Branches Location]
    A --> D[Policies and FAQs]
    B --> E[Merge Data]
    C --> E
    D --> E
    E --> F[JavaScript Data Preparation]
    F --> G[Supabase Vector Store]
    H[Ollama - BGE-M3 Embeddings] -.-> G
    I[Document Loader] -.-> G
```

This workflow retrieves information from three Supabase tables, prepares the documents and stores their vector embeddings for semantic search.

### Workflow 2: Customer Service AI Agent

```mermaid
graph TD
    A[Customer] --> B[Telegram Trigger]
    B --> C[AI Agent]
    D[Google Gemini] -.-> C
    E[Conversation Memory] -.-> C
    F[Supabase Vector Store] <--> C
    G[Ollama - BGE-M3] -.-> F
    C --> H[Telegram Send Message]
    H --> A
```

This workflow receives customer messages, retrieves relevant information from the knowledge base, and generates responses using Google Gemini.

## 📊 Knowledge Base

The knowledge base consists of three categories:

- Courses and Pricing
- Branch Locations
- Policies and FAQs

## ✨ Key Features

- Automated customer support
- Retrieval-Augmented Generation
- Semantic search
- Conversation memory
- Multilingual responses
- Telegram integration
- Knowledge-based responses
- Organized messages with relevant emojis

## 📂 Project Workflows

- [Knowledge Base Ingestion](knowledge-base-ingestion-public.json)
- [Customer Service AI Agent](customer-service-agent-public.json)

## 🔒 Security

Private credentials and deployment-specific identifiers have been removed from the published workflows.

Users must configure their own credentials and knowledge base before running the project.
## 📸 Project Screenshots

### Knowledge Base Ingestion

![Knowledge Base Ingestion](ingestion-workflow.png)

### Customer Service AI Agent

![Customer Service AI Agent](customer-service-workflow.png)

### Telegram Chatbot Demo

![Telegram Chatbot Demo](telegram-demo.png)
## 🚀 Setup Instructions

### Prerequisites

- n8n
- Supabase account
- Ollama
- Google Gemini API key
- Telegram Bot Token

### Installation

1. Download and import both JSON workflows into n8n.
2. Install the BGE-M3 embedding model:

   ```bash
   ollama pull bge-m3
   ```

3. Configure the Supabase database and knowledge base.
4. Enable pgvector and configure the `documents` table
   with 1024-dimensional embeddings and the
   `match_documents` function.
5. Configure your Supabase, Gemini, Ollama,
   and Telegram credentials in n8n.
6. Execute the Knowledge Base Ingestion workflow.
7. Configure a publicly reachable HTTPS webhook
   and activate the Customer Service AI Agent workflow.
8. Test the chatbot through Telegram.

### Note

The published workflows do not include private
credentials or the original academy database.
You must provide your own knowledge base and
credentials before running the project.

## 👨‍💻 Developer

**Moataz Elgohary**

Developed as an AI Automation course project.
