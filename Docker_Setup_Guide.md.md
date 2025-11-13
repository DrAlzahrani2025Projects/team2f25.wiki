# 🐳 Docker Setup Guide — CSUSB Internship Finder (team2f25)

This guide walks you through installing Docker, building the image, running the container, and managing updates for the **CSUSB Internship Finder**.

---

## 1) Prerequisites

- **Docker Desktop** installed and running  
  - Windows: use **WSL2** (recommended) or Git Bash for shell commands  
- **Git** installed (to clone the repo)  
- Internet connection

Verify Docker is working:
```bash
docker --version
docker info
```

---

## 2) Get the Source Code (Clean Start)

```bash
rm -rf team2f25            # remove old copy if it exists
git clone https://github.com/DrAlzahrani2025Projects/team2f25.git
cd team2f25
```

(Optional) Make helper scripts executable (Linux/macOS/WSL/Git Bash):
```bash
chmod +x scripts/startup.sh scripts/cleanup.sh
```

---

## 3) (Option A) Build & Run with Scripts  ✅ *Easiest*

This will build the image and start the container automatically.

```bash
./scripts/startup.sh
```

Access the app:
- Local URL → **http://localhost:5002/team2f25**

Stop & clean up later:
```bash
./scripts/cleanup.sh            # stop & remove container/image
./scripts/cleanup.sh --hard     # also remove ./data if used
```

---

## 4) (Option B) Build & Run Manually

### Build the image
```bash
docker build -f docker/Dockerfile -t team2f25-streamlit .
```

### Run the container (PowerShell)
```powershell
docker run -d `
  -p 5002:5002 `
  --name team2f25 `
  team2f25-streamlit
```

### Run the container (bash/zsh)
```bash
docker run -d   -p 5002:5002   --name team2f25   team2f25-streamlit
```

Open the app: **http://localhost:5002/team2f25**

---

## 5) Configuration (Ports & Base Path)

Environment variables (optional):
- `PORT` — internal port (default `5002`)
- `BASE_URL` — base path (default `/team2f25`)

**Example (PowerShell):**
```powershell
docker run -d `
  -p 8080:5002 `
  -e PORT=5002 `
  -e BASE_URL="/internships" `
  --name team2f25 `
  team2f25-streamlit
```
Open → **http://localhost:8080/internships**

**Example (bash/zsh):**
```bash
docker run -d   -p 8080:5002   -e PORT=5002   -e BASE_URL="/internships"   --name team2f25   team2f25-streamlit
```

---

## 6) Managing the Container

```bash
# see running containers
docker ps

# view logs
docker logs -f team2f25

# stop / start
docker stop team2f25
docker start team2f25

# remove container
docker rm team2f25

# remove image
docker rmi team2f25-streamlit
```

---

## 7) Updating to the Latest Version

```bash
# inside the repo
git pull origin main

# rebuild & restart (manual)
docker stop team2f25 || true
docker rm team2f25 || true
docker build -f docker/Dockerfile -t team2f25-streamlit .
docker run -d -p 5002:5002 --name team2f25 team2f25-streamlit

# or simply rerun the helper scripts
./scripts/cleanup.sh
./scripts/startup.sh
```

---

## 8) Common Issues & Fixes

- **Port already in use (0.0.0.0:5002)**  
  Use another host port: `-p 5003:5002`

- **Permission denied on scripts (Windows)**  
  Run in **Git Bash** or **WSL**, then: `chmod +x scripts/*.sh`

- **Container exits immediately**  
  Check logs: `docker logs team2f25`

- **Cannot connect from other devices**  
  Ensure you’re mapping the port and using the host IP: `http://<host-ip>:5002/team2f25`

---

## 9) Quick Commands 

```bash
# build
docker build -f docker/Dockerfile -t team2f25-streamlit .

# run (default)
docker run -d -p 5002:5002 --name team2f25 team2f25-streamlit

# run (custom path/port)
docker run -d -p 8080:5002   -e PORT=5002 -e BASE_URL="/internships"   --name team2f25 team2f25-streamlit

# stop/remove
docker stop team2f25 && docker rm team2f25

# cleanup image
docker rmi team2f25-streamlit
```

---

## 10) Hosted & Colab (Alternative Access)

- Hosted (CSUSB): **https://sec.cse.csusb.edu/team2f25**  
- Colab: **https://colab.research.google.com/drive/1ziLOvU7CpqMwhXzOjQ0TL9gU5D9jNCgo#scrollTo=CByYPUtDGy-L**

---


