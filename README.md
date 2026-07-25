AIVOA - Pharma QMS Customer Complaint Copilot

Developer: B. Sai Shashank
Project: AIVOA Round 1 Full Stack Developer Assessment

Project Overview
An AI-powered Customer Complaint Management System built for the pharmaceutical manufacturing industry. This application streamlines the intake of quality complaints (API & FDF) by utilizing an AI agent to automatically parse documents, extract key entities, and conduct initial risk assessments before committing the data to a permanent Quality Management System (QMS) ledger.

Implemented Features & Bonus Objectives
•	Automated Data Extraction: Parses uploaded PDFs, text files, and emails to populate QMS fields.
•	Interactive AI Copilot: Allows QA personnel to use natural language to update or correct extracted fields via a chat interface.
•	Complaint Completeness Checker (Bonus): Ensures all mandatory fields are present before allowing a ledger commit.
•	AI Risk Classification (Bonus): Automatically evaluates the defect description to suggest a severity level (Critical, Major, Minor).
•	Duplicate Complaint Detection (Bonus): Cross-references batch numbers to flag potential duplicate entries.
•	CAPA Recommendation (Bonus): Generates initial Corrective and Preventive Action (CAPA) suggestions based on the defect category.

Technology Stack
•	Frontend: React, Vite, Tailwind CSS, Redux Toolkit
•	Backend: Python 3.12, FastAPI, SQLAlchemy, SQLite (Development default)
•	AI Framework: LangGraph
•	LLM Provider: Groq (gemma2-9b-it model)

Getting Started & Installation
Prerequisites
Download the aivoa.zip
•	Node.js (v18+ recommended)
•	Python 3.12
•	Groq API Key (Generate a free API key from the Groq Console: https://console.groq.com/keys)
1. Backend Setup (Python / FastAPI)
1.	Open your terminal and navigate to the backend directory: cd backend
2.	Create and activate a virtual environment: python -m venv venv On Windows use: venv\Scripts\activate On Mac/Linux use: source venv/bin/activate
3.	Install the required Python dependencies: pip install -r requirements.txt
4.	Create a .env file in the backend directory and add your Groq API key: GROQ_API_KEY=your_actual_api_key_here
5.	Start the FastAPI server: uvicorn app.main:app --reload --port 8000 (The backend will be available at http://localhost:8000. The SQLite database will automatically initialize on the first run).
2. Frontend Setup (React / Vite)
1.	Open a new terminal window and navigate to the frontend directory: cd frontend
2.	Install the necessary Node modules: npm install
3.	Start the Vite development server: npm run dev (The frontend will be available at http://localhost:5173).
   
Testing the Application
A sample_docs/ folder is included in the repository containing synthetic pharmaceutical complaints (PDFs and TXT files).
1.	Open the frontend in your browser.
2.	Drag and drop any of the sample files into the AI Copilot dropzone.
3.	Observe the AI extracting fields, generating a risk assessment, and checking for duplicates.
4.	Use the chat bar to make manual corrections (e.g., "Change the affected quantity to 500").
5.	Click "Commit to QMS Ledger" to permanently save the record to the backend database.

