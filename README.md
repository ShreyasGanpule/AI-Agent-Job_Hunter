# AI-Agent-Job_Hunter.
An autonomous, agentic AI system built on n8n that automates the job hunting process. It reads a candidate's resume, autonomously searches for relevant roles across multiple platforms, deduplicates findings and saves them in .xlsx format. This project demonstrates practical implementation of Agentic AI.



## 🌟 Key Features

- **Autonomous Agentic Reasoning:** The AI Agent doesn't just follow a linear script; it reads the resume, decides which job titles and cities to search, and dynamically adjusts its strategy if initial searches yield poor results.
- **Smart Deduplication:** Uses MD5 hashing of job URLs to generate unique `Job IDs`, ensuring the system never saves or emails the same job twice.
- **Quality Control:** 
  1. **The Agent:** Filters out clearly irrelevant jobs during the search phase.
- **Multi-Source Search:** Integrates both **SerpApi** (Google Jobs for local/city-specific roles) and **Jobicy API** (for global remote roles).
- 


## 🏗️ System Architecture

### The Job Hunter (Agentic Workflow)
The "Brain" of the operation. It uses an LLM (`gpt-5-mini`) equipped with 5 custom tools:
- **Read Resume:** Fetches the candidate's skills, experience, and target locations from Google Sheets.
- **Search Jobs in a City:** Queries SerpApi for local roles.
- **Search Remote Jobs:** Queries Jobicy for remote roles.
- **Check Saved Jobs:** Ensures no duplicates are processed.
- **Save Job:** Appends or updates the Google Sheet with new findings.


## 🚀 Setup & Installation

Prerequisites
    An n8n instance.
    A Google Cloud project with Sheets and Gmail APIs enabled.
    A free SerpApi account (for Google Jobs).
    n8n Gateway credits.

Step 1: Prepare the Database
Create a Google Sheet named Job Tracker with exactly two tabs:

    Resume: 
        A1: Name | B1: Resume
        A2: [Candidate Name] | B2: [Full Resume Text including skills, years of exp, target cities/roles]
    Jobs: 
        Row 1 Headers: Job ID, Found On, Title, Company, Location, Link, Why it Fits, Score, Verifier Note, Status

Step 2: Import the Workflow

    Open your n8n instance.
    Create a new workflow.

Step 3: Configure Credentials & Nodes
Open the nodes with red warnings and configure:

    Google Sheets Nodes: Connect your Google OAuth2 credential and paste your Sheet URL.
    OpenAI Chat Model: Connect your OpenAI API credential (Model: gpt-5-mini).
    Search Jobs in a city: Connect your SerpApi credential (Query Auth).
    Search remote jobs: No auth required, just ensure the URL is correct.
