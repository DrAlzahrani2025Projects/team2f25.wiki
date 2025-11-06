#  CSUSB Internship Finder — User Guide

Your conversational assistant for discovering internship opportunities from the CSUSB website.  
This guide explains installation, configuration, running with Docker, and using the chat experience effectively.

---

##  What it is
A **Streamlit web app** that chats with you to clarify your internship interests, then searches the CSUSB internship listings and presents results in a clean table with direct links.

**Built with**
- Python & Streamlit  
- Docker for containerized deployment  
- CSUSB Internship Data (API/Scraper)  

---

##  Key Features
-  Chat interface to refine internship field, type, and timeframe  
-  Smart filters for department and major  
-  Time-based search (e.g., “Spring 2025”, “next summer”)  
-  Table view with title, department, type, location, and link  
-  Suggestions when no results are found  

---

##  Prerequisites
To run the app locally with Docker, you need:
- Docker Desktop  
- Internet connection  
- (Windows) WSL2 for Docker integration  

---

##  Run with Docker
The repository includes a production-ready Dockerfile that sets a base URL path for easy hosting.

### Build and Run (PowerShell)
```powershell
# From the repo root
docker build -f docker/Dockerfile -t team2f25-streamlit .

docker run -d `
  -p 5002:5002 `
  --name team2f25 `
  team2f25-streamlit
```
Open in browser: **http://localhost:5002/team2f25**

---

### Stop and Remove the Container
```powershell
docker stop team2f25
docker rm team2f25
```

### Optional Cleanup
```powershell
docker rmi team2f25-streamlit
```

---

### Using the Provided Bash Scripts
(For Linux/macOS or Windows via WSL/Git Bash)

- `scripts/startup.sh` — Builds and runs the container  
- `scripts/cleanup.sh` — Stops and removes the container/image (`--hard` also removes ./data)

---

##  Using the App
Open the app: **http://localhost:5002/team2f25**

### Start Chatting
Describe your interests naturally:
> “Find computer science internships for Spring 2025”  
> “Show paid on-campus internships in business”

The assistant may ask brief follow-ups before showing results.

### Filters
You can specify:
- Type → paid | remote | on-campus | volunteer  
- Field/Department → Computer Science, Marketing, etc.  
- Result count → “Show 5 internships” (default 10)

### Date Examples
- “This semester”   •  “Next summer”   •  “Spring 2025”  
- “Fall internships”   •  “Any time”

### Results
* The app displays a table:
>  > Title | Department | Type | Location | 🔗 Link |
* If nothing matches, the assistant suggests broader searches.

---

##  Tips
- Be specific (“paid CS internships Spring 2025”)  
- Include semester or season  
- Limit to 5–20 results  
- Add filters (“remote”, “on-campus”)  

---

##  Troubleshooting
**Port already in use (0.0.0.0:5002)**  
Change port mapping: `-p 5003:5002`
***


**No results found**  
Try broader keywords or remove filters.

***

**Network error**  
Check your internet; the app auto-retries temporary failures.

***

---

##  Advanced Configuration
These environment variables tune app behavior.

**Variables**
- `PORT` → default `5002`  
- `BASE_URL` → default `/team2f25`

**Example**
```powershell
docker run -d `
  -p 5002:5002 `
  -e PORT=5002 `
  -e BASE_URL="/team2f25" `
  --name team2f25 `
  team2f25-streamlit
```

**Custom Example**
```powershell
docker run -d `
  -p 8080:5002 `
  -e PORT=5002 `
  -e BASE_URL="/internships" `
  --name csusb-internship `
  team2f25-streamlit
```
Then open → **http://localhost:8080/internships**

---

##  Where Else It’s Available
- Hosted (CSUSB): [https://sec.cse.csusb.edu/team2f25](https://sec.cse.csusb.edu/team2f25)  
- Google Colab Notebook: [Open in Colab](https://colab.research.google.com/drive/1ziLOvU7CpqMwhXzOjQ0TL9gU5D9jNCgo#scrollTo=CByYPUtDGy-L)

---

##  Uninstall / Cleanup
```powershell
docker stop team2f25
docker rm team2f25
# optional
docker rmi team2f25-streamlit
```

---

##  FAQ
* **What data leaves my machine?**  
Only your search queries to the CSUSB site; no personal data is stored.


* **Does it support REST APIs?**  
No — this is a Streamlit web app for browser use.


* **Can I change the number of results?**  
Yes — say “show 5 internships” (default 10).

* **Can I filter by type?**  
Yes — “paid”, “remote”, “on-campus”, or “volunteer”.


---
