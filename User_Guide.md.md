# CSUSB Internship Finder — User Guide

Your conversational assistant for discovering internship opportunities from the CSUSB website.
This guide covers installation, configuration, running with Docker, and how to use the chat experience effectively.

## What it is

A Streamlit web app that chats with you to clarify your internship interests, then searches the CSUSB Internship listings and presents results in a clean table with direct links.
It helps students quickly find relevant opportunities by field, semester, and type.

## Key features

💬 Natural chat to refine internship field, type (paid, remote, on-campus), and time frame

🔍 Smart filtering for majors, departments, and locations

📅 Supports semester or season-based searches (e.g., “Spring 2025”, “next summer”)

📋 Results table with Title, Department, Type, Location, and 🔗 direct link

💡 Suggestions when no results match your criteria

## Prerequisites

This guide focuses on running the app with Docker.

You’ll need:

> > * Docker Desktop

> > * Internet connection to access CSUSB internship listings

> > * On Windows, using WSL2 is recommended for smoother Docker integration

## Run with Docker

The repo includes a production-friendly Dockerfile that sets a base URL path for easy reverse-proxying.

### Build and run (PowerShell)

# From the repo root
docker build -f docker/Dockerfile -t team2f25-streamlit .

docker run -d `
  -p 5002:5002 `
  --name team2f25 `
  team2f25-streamlit


* Open the app at:
👉 http://localhost:5002/team2f25

### Stop and remove the container later

docker rmi team2f25-streamlit

### Optional cleanup of image

docker rmi team2f25-streamlit

### If you prefer using the provided bash scripts (Linux/macOS or Windows via WSL/Git Bash)

scripts/startup.sh builds and runs the container automatically

scripts/cleanup.sh stops and removes the container and image
(use --hard to also remove stored data)

## Using the app

Open the app in your browser

 > Docker:
>  👉 http://localhost:5002/team2f25

### Start chatting

*  Describe your internship interests in natural language, such as:

> “Find computer science internships for Spring 2025”
> “Show me paid on-campus internships in marketing”

*  The assistant may ask focused follow-up questions to refine your search.

### Pick internship type and scope

You can specify:

**Type: **paid, remote, on-campus, volunteer

**Field/Department:** e.g., Computer Science, Accounting, Nursing

**Number of results: **“Show 5 internships” (default is 10)

### Add date constraints (optional)

Examples it understands:

> > “This semester”
> > “Next summer”
> > “Spring 2025”
> > “Fall internships”
> > Or say “any time” to ignore date filters

### ## Review results

* Results appear in a table
* If no results are found, the assistant suggests broader or alternative searches.

## Tips for better results

* Be specific: “Paid computer science internships in Spring 2025” works better than “internships”
* Include a semester or timeframe when possible
* Use 5–20 results for best performance
* Add type filters (“remote”, “on-campus”, “paid”) to narrow searches

## Troubleshooting

* **Docker port already in use (0.0.0.0:5002)**
> > Stop whatever is using that port, or change the mapping (-p 5003:5002).
*** No results found**
> > Try broader keywords, remove strict filters, or adjust the timeframe.
*** Network or source errors**
> > Check your internet connection and retry. The app automatically retries temporary network issues.

## Advanced configuration

These environment variables tune behavior:

* **PORT:** default 5002
*** BASE_URL:** default /team2f25

Pass them as -e flags to docker run, for example:

docker run -d `
  -p 5002:5002 `
  -e PORT=5002 `
  -e BASE_URL="/team2f25" `
  --name team2f25 `
  team2f25-streamlit

**Example (custom settings):**

docker run -d `
  -p 8080:5002 `
  -e PORT=5002 `
  -e BASE_URL="/internships" `
  --name csusb-internship `
  team2f25-streamlit

**Open the app at:**
👉 http://localhost:8080/internships

### **Where else is it available?**

**Hosted (CSUSB):** https://sec.cse.csusb.edu/team2f25

**Google Colab Notebook:** [Open in Colab](https://colab.research.google.com/drive/1ziLOvU7CpqMwhXzOjQ0TL9gU5D9jNCgo#scrollTo=CByYPUtDGy-L)

### Uninstall/cleanup

**Docker (PowerShell):**

docker stop team2f25
docker rm team2f25
# optional
docker rmi team2f25-streamlit

## ### FAQ

* What data leaves my machine?
> > Your search queries go to the CSUSB internship website. No personal data is stored.

* Does it support REST APIs for external callers?
> > No — it’s a Streamlit web app for interactive browser use.

* Can I change the number of results?
> > Yes — say “show 5 internships.” Default is 10.

* Can I filter by internship type?
> > Yes — try “paid”, “remote”, “on-campus”, or “volunteer”.


