<div align="center">

<h1>🔍 Deep Research Agent</h1>
<p><strong>An Autonomous, Multi-Agent Orchestration System Powered by LangChain and Gemini</strong></p>

<p>
  <a href="https://www.python.org/">
    <img src="https://img.shields.io/badge/Python-3.9%2B-blue?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  </a>
  <a href="https://python.langchain.com/">
    <img src="https://img.shields.io/badge/LangChain-Integration-green?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain">
  </a>
  <a href="https://streamlit.io/">
    <img src="https://img.shields.io/badge/Streamlit-App-red?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
  </a>
  <a href="https://deepmind.google/technologies/gemini/">
    <img src="https://img.shields.io/badge/Google-Gemini_2.5-orange?style=for-the-badge&logo=google&logoColor=white" alt="Gemini">
  </a>
</p>

</div>

<br>

> **The Deep Research Agent** is an advanced AI research assistant designed to handle complex, open-ended queries. By leveraging multi-agent orchestration, the system autonomously breaks down tasks, gathers real-time web data, synthesizes deep insights, and critically evaluates its own output to deliver highly polished, verifiable reports.

## 📑 Table of Contents
- [Overview & Architecture](#-architecture-multi-agent-orchestration)
- [Key Features](#-key-features)
- [Technical Stack](#-technical-stack)
- [Getting Started](#-getting-started)
- [System Capabilities](#-system-capabilities--portfolio-highlights)

---

## 🧠 Architecture: Multi-Agent Orchestration

The core strength of this application lies in its highly structured, multi-step agentic pipeline. Instead of relying on a single monolithic LLM prompt, the system delegates specific responsibilities to specialized agents, mimicking a real-world research team.

### The Pipeline Workflow

```mermaid
graph TD
    A[User Topic] -->|Initiates Research| B[1. Search Agent]
    B -->|Provides Initial Context & URLs| C[2. Reader Agent]
    C -->|Scrapes Deep Content| D[3. Writer Agent]
    D -->|Drafts Structured Report| E[4. Critic Agent]
    E -->|Evaluates & Scores| F[Final Output]
    
    classDef primary fill:#2b313e,stroke:#4a90e2,stroke-width:2px,color:#fff;
    class A,F primary;