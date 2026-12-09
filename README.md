
# 🧠 ResearchMind – Multi-Agent AI Research System

ResearchMind is an AI-powered multi-agent research system built using **LangChain, Python, and Streamlit**. It automates the research process using specialized AI agents that collaborate to search the web, extract relevant information, generate detailed research reports, and evaluate the final output.

## 🚀 Live Demo

[Multi-Agent AI Research System](https://multi-agent-ai-research-system-mqvqpkgrhjvmpygskmx6wu.streamlit.app/)

## ✨ Features

- **Search Agent:** Searches for recent, reliable, and relevant information about a given research topic.
- **Reader Agent:** Scrapes and extracts detailed content from relevant web resources.
- **Writer Chain:** Generates structured and comprehensive research reports using the collected sources.
- **Critic Chain:** Reviews the generated report and provides feedback on its quality.
- **Interactive UI:** Provides a user-friendly Streamlit interface to run the research pipeline.
- **Report Download:** Allows users to download the final research report in Markdown format.
- **Pipeline Tracking:** Displays the progress of each research stage.

## 🏗️ System Architecture

The system follows a sequential multi-agent workflow:

1. User enters a research topic.
2. **Search Agent** gathers relevant web information.
3. **Reader Agent** extracts detailed information from selected resources.
4. **Writer Chain** generates a structured research report.
5. **Critic Chain** evaluates the generated report.
6. Final report and critic feedback are displayed in the Streamlit application.

## 🛠️ Tech Stack

- **Programming Language:** Python
- **AI Framework:** LangChain
- **Multi-Agent Workflow:** LangChain Agents and Chains
- **Frontend:** Streamlit
- **LLM Provider:** Groq
- **Web Research:** Tavily Search and Web Scraping Tools
- **Environment Management:** Python dotenv
- **Version Control:** Git and GitHub

## 📂 Project Structure

```text
Multi-Agent-AI-Research-System/
│
├── agents.py              # AI agent and chain definitions
├── app.py                 # Streamlit application
├── pipeline.py            # Research pipeline logic
├── tools.py               # Research and web tools
├── requirements.txt       # Project dependencies
├── .env                   # API keys (not uploaded)
├── .env.example           # Environment variable template
├── .gitignore             # Files excluded from Git
└── README.md              # Project documentation
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/KhushiKumariSingh/Multi-Agent-AI-Research-System.git
```

### 2. Navigate to the Project Directory

```bash
cd Multi-Agent-AI-Research-System
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the root directory and add the required API keys:

```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
```

Use the actual environment variable names referenced in your project files.

**Important:** Never upload your `.env` file or actual API keys to GitHub.

### 6. Run the Application

```bash
streamlit run app.py
```

The application will open in your browser.

## 🔍 Example Research Topics

- Large Language Models and AI Agents
- Quantum Computing Breakthroughs
- CRISPR Gene Editing
- Renewable Energy Technologies
- Recent Developments in Artificial Intelligence

## 🎯 Project Objective

The objective of ResearchMind is to demonstrate how multiple specialized AI agents can collaborate to automate complex research tasks, reduce manual information gathering, and generate structured research reports.

## 👩‍💻 Author

Khushi Kumari Singh

- GitHub: [KhushiKumariSingh](https://github.com/KhushiKumariSingh)
- LinkedIn: [Khushi Kumari Singh](https://www.linkedin.com/in/khushi-kumari-singh-7252a7322/)
