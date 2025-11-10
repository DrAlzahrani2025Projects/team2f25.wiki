`<html>
<body>
<!--StartFragment--><h2 data-start="334" data-end="367">🧩 <strong data-start="340" data-end="367">Bill of Materials (BoM)</strong></h2>
<h3 data-start="369" data-end="399">1. <strong data-start="376" data-end="399">Software Components</strong></h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Category | Component | Description / Function | Source
-- | -- | -- | --
Frontend | Streamlit | Builds the interactive web UI for the Internship Finder. | Python package
Backend | FastAPI | Provides API endpoints for navigation, scraping, and LLM queries. | main.py, backend_navigator.py
Scraping & Automation | Playwright | Handles dynamic web scraping (JS-heavy pages). | playwright_fetcher.py, scraper.py
  | BeautifulSoup4 | Parses HTML content to extract links and text. | scraper.py, playwright_fetcher.py
LLM Integration | LangChain + langchain_ollama | Interfaces with local Ollama LLM models for reasoning, extraction, and conversation. | All major scripts
Data Management | Pandas | Manages scraped internship data, caching, and CSV/Parquet output. | scraper.py, app.py
Containerization | Docker | Containerizes the web app for deployment. | Dockerfile, entrypoint.sh
Runtime Environment | Python 3.10+ | Main programming language for the project. | Required environment
PDF & DOCX Parsing | PyPDF, python-docx | Used for resume parsing features. | resume_parser.py, resume_manager.py
Security | Burp Suite CE, OWASP ZAP, Docker Scout | Required for vulnerability scanning and mitigation reports. | Course requirement
Data Storage | Parquet & JSON | Used for caching internship listings and resumes. | app.py

</div></div><!--EndFragment-->
</body>
</html>🧩 Bill of Materials (BoM)
1. Software Components
Category	Component	Description / Function	Source
Frontend	Streamlit	Builds the interactive web UI for the Internship Finder.	Python package
Backend	FastAPI	Provides API endpoints for navigation, scraping, and LLM queries.	main.py, backend_navigator.py
Scraping & Automation	Playwright	Handles dynamic web scraping (JS-heavy pages).	playwright_fetcher.py, scraper.py
	BeautifulSoup4	Parses HTML content to extract links and text.	scraper.py, playwright_fetcher.py
LLM Integration	LangChain + langchain_ollama	Interfaces with local Ollama LLM models for reasoning, extraction, and conversation.	All major scripts
Data Management	Pandas	Manages scraped internship data, caching, and CSV/Parquet output.	scraper.py, app.py
Containerization	Docker	Containerizes the web app for deployment.	Dockerfile, entrypoint.sh
Runtime Environment	Python 3.10+	Main programming language for the project.	Required environment
PDF & DOCX Parsing	PyPDF, python-docx	Used for resume parsing features.	resume_parser.py, resume_manager.py
Security	Burp Suite CE, OWASP ZAP, Docker Scout	Required for vulnerability scanning and mitigation reports.	Course requirement
Data Storage	Parquet & JSON	Used for caching internship listings and resumes.	app.py
2. AI / LLM Tools
Tool	Purpose	Configuration
Ollama	Local LLM inference engine. Required for LangChain integration.	Default host: http://127.0.0.1:11434
Model	qwen2.5:0.5b (default)	Small local model for extraction and chat reasoning.
LangChain	Provides structured prompt templates and model chaining.	
Alternative Models	Gemini, ChatGPT, Perplexity, Grok	Suggested generative AI tools per course spec.
3. Project Infrastructure
Layer	Tool / Service	Purpose
Version Control	GitHub	Required for storing all project code, documentation, and Docker setup.
Deployment	CSUSB CSE Web Server	Target deployment: https://sec.cse.csusb.edu/team4f25 (Internship Finder).
IDE	Visual Studio Code	Recommended IDE for Python + Docker development.
Collaboration	Slack / Zoom / Google Sheets	Used for team communication and progress tracking.
4. Documentation Artifacts
Deliverable	Description	Responsible Category
Software Requirements Specification (SRS)	Defines detailed software features and use cases.	Documentation Team
Architecture & Low-Fidelity Diagrams	Describes the structure of LLM pipeline, backend API, and UI.	Documentation Team
Progress Sheet	Weekly Scrum tracking document.	Project Manager
Wiki / README.md	Explains repository contents and setup steps.	Documentation Team
Burp & ZAP Reports	Security vulnerability documentation.	Infrastructure Team
5. Hardware / Environment
Component	Purpose	Requirement
Local Machine	Development / Testing	≥8 GB RAM, Docker installed
Server	Deployment	CSUSB CSE VM with Docker Engine
Network	Internet access for Playwright & CSUSB sites	Required for scraping
6. Course-Required Links (For Validation & Reference)

[CSUSB Internship & Careers Page](https://www.csusb.edu/cse/internships-careers)

[GitHub Team Repository](https://github.com/DrAlzahrani2025Projects/team4f25)

[Burp Suite Docs](https://portswigger.net/burp/documentation/desktop)

[OWASP ZAP Docs](https://www.zaproxy.org/)

[Docker Scout Docs](https://docs.docker.com/scout)

[SRS Template (GMU)](https://cs.gmu.edu/~rpettit/files/project/SRS-template.doc)

7. Team Composition (from Project Guidelines)
Role	Quantity	Responsibilities	Source
UI Developers	2	Streamlit interface, CSS styling, animations	
Business Logic Developers	2	LLM integration, query parsing, backend logic	
Backend Developer	1	FastAPI endpoints, Playwright navigation, Docker setup	
Project Manager	1	Weekly reporting, progress tracking	
8. Security and Compliance Requirements

Implement rate limiting (≤10 queries/minute)

Conduct vulnerability scans with Burp Suite CE and ZAP

Fix all detected vulnerabilities

Include Docker Scout report for image security

9. Key Scripts
File	Purpose
app.py	Streamlit frontend app
backend_navigator.py	FastAPI backend LLM-guided crawler
scraper.py	Internship page scraper
playwright_fetcher.py	Playwright wrapper for HTML extraction
resume_parser.py	Extracts structured résumé data
resume_manager.py	Manages LLM résumé queries
query_to_filter.py	Converts natural language to search filters
main.py	FastAPI LLM microservice entrypoint
entrypoint.sh	Container startup script
Dockerfile	Defines container build configuration`