# 🤖 FutureTech Academy – Customer Service AI Agent

## 📌 Project Overview

An AI-powered customer service chatbot developed as a course project to automate customer support for FutureTech Academy through Telegram.

The system uses Retrieval-Augmented Generation (RAG) to provide relevant answers based on the academy's knowledge base.

## 🎯 Project Objectives

- Automate repetitive customer inquiries.
- Provide information about courses and pricing.
- Answer questions about branch locations.
- Explain academy policies and FAQs.
- Reduce AI hallucinations through knowledge retrieval.
- Maintain conversation context.

## 🛠️ Technologies Used

- n8n – Workflow Automation
- Ollama – Large Language Models
- BGE-M3 – Embedding Model
- Supabase – Database and Vector Store
- Telegram Bot API – User Interface
- RAG – Retrieval-Augmented Generation

## ⚙️ System Architecture

The system consists of two main workflows.

### 1. Knowledge Base Ingestion

- Retrieve data from Supabase tables.
- Merge and prepare documents.
- Generate vector embeddings using BGE-M3.
- Store embeddings in Supabase Vector Store.

### 2. Customer Service AI Agent

- Receive customer messages through Telegram.
- Process messages using the AI Agent.
- Retrieve relevant information from the vector store.
- Maintain conversation context using Simple Memory.
- Generate and send responses through Telegram.

## 📊 Knowledge Base

The knowledge base consists of three categories:

- Courses and Pricing
- Branch Locations
- Policies and FAQs

## ✨ Key Features

- Automated customer support
- Knowledge-based responses
- Semantic search
- Conversation memory
- Telegram integration
- Local language model integration

## 👨‍💻 Developer

Moataz Elgohary

Developed as an AI Automation course project.
