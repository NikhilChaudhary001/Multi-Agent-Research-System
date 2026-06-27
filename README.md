# 🤖 Multi-Agent Research System

An AI-powered Multi-Agent Research System built using **LangChain**, **LangGraph**, **Google Gemini**, **Tavily Search API**, and **Streamlit**.
The application automates the complete research workflow by coordinating multiple specialized AI agents to search the web, extract relevant information, generate structured research reports, and evaluate report quality.

---

## 🚀 Features

- 🔍 **Search Agent**
  - Performs real-time web searches using the Tavily Search API.
  - Retrieves reliable sources with titles, URLs, and content snippets.

- 📄 **Reader Agent**
  - Selects the most relevant webpage from search results.
  - Extracts and cleans webpage content using BeautifulSoup.

- ✍️ **Writer Agent**
  - Generates well-structured research reports using Google Gemini.
  - Organizes reports into Introduction, Key Findings, Conclusion, and Sources.

- 📝 **Critic Agent**
  - Reviews the generated report.
  - Assigns a quality score.
  - Provides strengths, improvement suggestions, and an overall verdict.

- 🌐 **Interactive Streamlit Interface**
  - User-friendly web application for generating AI-powered research reports.

---

## 🏗️ Project Architecture
```
User Input
      ▼
Search Agent
      ▼
Reader Agent
      ▼
Writer Agent
      ▼
Critic Agent
      ▼
Final Research Report
```

---

## 🛠️ Tech Stack

- Python
- Streamlit
- LangChain
- LangGraph
- Google Gemini API
- Tavily Search API
- BeautifulSoup
- Requests
- Python-dotenv

---

## 📂 Project Structure

```
Multi-Agent-Research-System/
│
├── app.py              # Streamlit application
├── agents.py           # Search, Reader, Writer & Critic agents
├── pipeline.py         # Multi-agent workflow orchestration
├── tools.py            # Custom LangChain tools
├── requirements.txt
├── .gitignore
└── README.md
```

---

## ⚙️ Workflow

1. User enters a research topic.
2. Search Agent retrieves relevant information from the web.
3. Reader Agent extracts detailed content from the most relevant Source.
4. Writer Agent generates a structured research report.
5. Critic Agent evaluates the report and provides quality feedback.
6. The final report and evaluation are displayed through the Streamlit interface.

---

## 📈 Key Highlights

- Multi-Agent AI architecture
- Real-time web search integration
- Automated webpage scraping
- AI-powered report generation
- AI-based report evaluation
- Modular and reusable design
- Interactive Streamlit frontend
