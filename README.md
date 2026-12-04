# 🤖 AI-Powered LinkedIn Post Generator

An AI-powered LinkedIn Post Generator built using **LangChain** and **OpenRouter**. It generates professional LinkedIn posts based on user-provided topics and preferred languages using an intelligent conditional routing system.

The system automatically classifies topics into Technology or General categories and delegates post generation to the appropriate AI Writer Agent.

## 🚀 Project Overview

This project demonstrates a multi-agent AI workflow using LangChain.

Users provide:
- A topic.
- A preferred language.

The Routing Agent analyzes the topic and selects the appropriate Writer Agent to generate a professional LinkedIn post.

## ✨ Key Features

- **User Input:** Accepts custom topics and preferred languages.
- **Intelligent Classification:** Classifies topics as TECH or GENERAL.
- **Tech Writer Agent:** Generates professional posts about technology-related topics.
- **General Writer Agent:** Generates posts about education, leadership, productivity, personal growth, and other general topics.
- **Conditional Handover:** Automatically routes topics to the appropriate Writer Agent.
- **Multilingual Generation:** Generates posts in the language selected by the user.
- **Professional Writing:** Produces engaging posts with thoughtful questions or calls-to-action.
- **Interactive Interface:** Allows users to enter topics and languages dynamically.

## 🏗️ System Architecture

```text
             USER INPUT
                 |
          Topic + Language
                 |
                 ▼
          ROUTING AGENT
                 |
         Topic Classification
                 |
          ┌──────┴──────┐
          |             |
         TECH         GENERAL
          |             |
          ▼             ▼
     TECH WRITER   GENERAL WRITER
        AGENT          AGENT
          |             |
          └──────┬──────┘
                 |
                 ▼
          LINKEDIN POST
                 |
                 ▼
             USER OUTPUT
```

## 🧠 Agent Workflow

### 1. Routing Agent

Analyzes the user-provided topic and classifies it into one of two categories:

- TECH: Artificial Intelligence, Machine Learning, Data Science, Programming, Cybersecurity, and other technology-related topics.
- GENERAL: Education, Leadership, Productivity, Career Development, Motivation, and Personal Growth.

### 2. Tech Writer Agent

Generates professional LinkedIn posts about technology-related topics.

### 3. General Writer Agent

Generates professional LinkedIn posts about non-technology topics.

### 4. Conditional Handover

Uses LangChain's `RunnableBranch` to select the appropriate Writer Agent based on the classification result.

## 🛠️ Technologies Used

- Python
- LangChain
- LangChain Core
- LangChain OpenRouter
- OpenRouter API
- Large Language Models (LLMs)
- Google Colab

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/mdzubayereashraf/AI-Powered-LinkedIn-Post-Generator.git
```

```bash
cd AI-Powered-LinkedIn-Post-Generator
```

### Step 2: Install Dependencies

```bash
pip install -U langchain langchain-core langchain-openrouter python-dotenv
```

### Step 3: Configure OpenRouter API

Get an API key from:

https://openrouter.ai/settings/keys

Configure your API key securely:

```python
import os
from getpass import getpass

os.environ["OPENROUTER_API_KEY"] = getpass(
    "Enter your OpenRouter API Key: "
)
```

### Step 4: Initialize the LLM

```python
from langchain_openrouter import ChatOpenRouter

llm = ChatOpenRouter(
    model="openrouter/free",
    temperature=0.7,
    max_tokens=1024,
    timeout=120000,
    max_retries=0
)
```

### Step 5: Run the Notebook

Open the Jupyter Notebook:

`AI_Powered_LinkedIn_Post_Generator.ipynb`

Run the cells sequentially to initialize the agents and start generating LinkedIn posts.

## 💻 Usage Examples

### Example 1: Technology Topic in English

**Input:**

```python
generate_linkedin_post(
    topic="The Future of Artificial Intelligence in Healthcare",
    language="English"
)
```

**Expected Routing:**

`TECH → Tech Writer Agent`

The system generates a professional LinkedIn post in English.

### Example 2: General Topic in Bengali

**Input:**

```python
generate_linkedin_post(
    topic="শিক্ষার গুরুত্ব এবং একটি জাতির উন্নয়নে এর ভূমিকা",
    language="Bengali"
)
```

**Expected Routing:**

`GENERAL → General Writer Agent`

The system generates a professional LinkedIn post in Bengali.

## 🧪 Testing and Evaluation

The routing system was tested with four different topics.

| Topic | Expected Category | Result |
|---|---|---|
| Deep Learning and Neural Networks | TECH | PASS |
| How Education Changes Society | GENERAL | PASS |
| Cybersecurity in Modern Banking | TECH | PASS |
| Importance of Time Management | GENERAL | PASS |

**Routing Accuracy: 4/4 (100%)**

Note: This result represents the accuracy on four predefined test examples, not a general benchmark of classification performance.

## 📁 Project Structure

```text
AI-Powered-LinkedIn-Post-Generator/
│
├── AI_Powered_LinkedIn_Post_Generator.ipynb
│
├── README.md
│
└── requirements.txt
```

## 🔐 Security

- Never upload API keys to GitHub.
- Use environment variables to manage API credentials.
- Avoid sharing sensitive information in notebooks.

## ⚠️ Limitations

- Free OpenRouter models may experience rate limits or temporary availability issues.
- Topic classification depends on the LLM's response.
- Generated content should be reviewed before publishing.

## 🔮 Future Improvements

- Add a web interface using Streamlit.
- Support more topic categories.
- Add LinkedIn post formatting options.
- Implement automated hashtag generation.
- Improve classification accuracy with more test cases.
- Add post customization options for different audiences.

## 👨‍💻 Author

**Muhammad Zubayer E Ashraf**

Statistics Graduate | Aspiring Data Scientist & Machine Learning Engineer

---

⭐ If you find this project interesting, consider giving the repository a star!
