# Software Requirements Specification (SRS)
Project: CSUSB Internship Assistant (AI Internship Finder & Auto-Apply)

Version: 1.0 
 
Date: 2025-11-05 
 
Authors: Team2f25  

Status: Baseline  

# **1. Introduction**  
## 1.1 Purpose  

This SRS defines the scope, goals, functional requirements, and nonfunctional requirements for the CSUSB Internship Assistant. It is intended for stakeholders, instructors, product owners, analysts, designers, developers, testers, and maintainers to establish a shared understanding prior to (and during) implementation.

## **1.2 Document conventions**  

Mirrors IEEE SRS structure and terminology.  

Plain, implementation-agnostic language; code and design details appear only when they clarify a requirement.  

## **1.3 Intended audience and reading suggestions**  

Product owners & stakeholders: Read Sections 1–2 for scope and user context.  

Analysts & designers: Read Sections 2–5 for behavior and constraints.  

Testers: Read Sections 3–5 for acceptance criteria and quality attributes.  

Maintainers: Read Sections 5–6 for quality, compliance, and operational constraints.  

## **1.4 Product scope**  

The CSUSB Internship Assistant is a web-based, chat-driven helper that:  

* Finds internships from the CSUSB CSE “Internships & Careers” page and related institutional sources.  

* Understands user intent via conversational input.  

* Provides a two-phase apply flow:  
  Phase 1 — short questionnaire + (optional) résumé upload & parsing;  
  Phase 2 — match/rank postings, generate Application Kits (email, cover, ATS keywords, résumé bullets), and optionally auto-apply on common portals (Greenhouse/Lever).  

* Supports general Q&A (basic answers even if the LLM is unavailable; richer answers if an LLM is connected).  

Outcomes include faster discovery of relevant internships, improved application quality, and reduced friction for students preparing and submitting applications.   

## **1.5 References**  

* IEEE/ISO/IEC 29148: Requirements engineering.  

* CSUSB institutional policies on privacy, acceptable use, and accessibility.  

* Terms of use for job portals and LLM providers (including Ollama-hosted models).  

* Browser automation best practices and site-specific terms for application portals (e.g., Greenhouse, Lever).  

# **2. Overall description**  
## **2.1 Product perspective**  

* Context: Standalone web application with optional LLM integration. It scrapes the official CSUSB CSE internships page for links and metadata.  

* ### External interactions:  

    * Users via a chat UI and guided forms.  

    * LLM provider (e.g., Ollama) for natural-language answers and Application Kit drafting (optional but recommended).  

    * Browser automation (headless Chromium via Playwright) for limited auto-apply on supported portals.  

* ### High-level workflow:  
    * User query → (A) List internships or (B) “Apply” → Questionnaire + résumé parsing → Match & rank → Application Kits → (Optional) Auto-apply → Follow-ups. 

## **2.2 Product functions (high-level)**  

* F1. Conversational intake of questions and intents (e.g., “internships”, “apply for internships”). 

* F2. Internship discovery from the CSUSB CSE page with filtering by company/keywords.  

* F3. Apply flow with brief interview and résumé ingestion/extraction.

* F4. Matching & ranking postings to user profile (roles, skills, preferences).

* F5. Application Kit generation (email, cover, ATS keywords, résumé bullets).

* F6. Auto-apply (beta) for Greenhouse/Lever links (form fill + submit attempt).

* F7. General Q&A; works with simple rule-based answers if LLM is offline; richer with LLM.

## **2.3 User classes and characteristics**

* Primary: CSUSB students (undergrad/grad), varying tech proficiency, typically new to internships.

* Secondary: Career center staff/instructors assisting students.

* Accessibility: Inclusive design (keyboard navigation, screen reader compatibility, high contrast, clear language).

## **2.4 Operating environment**  

* Client: Modern browsers (Chrome/Edge/Safari) desktop; mobile browsers where feasible.  

* Server: Docker Compose, GitHub Codespaces, or cloud VM.  

* Data: CSUSB public web pages; optional LLM service via Ollama; transient session state; optional temporary cache.  

## **2.5 Design and implementation constraints**  

* Compliance: Align with CSUSB privacy and accessibility policies.  

* Legal/licensing: Respect portal terms of use; avoid prohibited automation; honor LLM/model licenses.  

* Resources: Semester timeline; small team; limited budget/compute; LLM usage may be CPU-only and small model sizes.  

* Technical: Rate limiting for user actions; scraping limited to institutional/publicly available pages; auto-apply only for permitted portals (Greenhouse/Lever) and best-effort.

## **2.6 User documentation**  

* Quick start: example prompts (“internships”, “apply for internships”).

* FAQ: résumé formats, what auto-apply supports, how matching works.

* Release notes and known limitations.

## **2.7 Assumptions and dependencies**  

* Assumptions: CSUSB internships page remains publicly available; typical student network conditions; users own their résumé content and consent to process it.

* Dependencies: Streamlit UI; Requests/BS4 for scraping; Playwright for automation; Ollama for LLM (optional); PDF/DOCX parsers.

# **3. External interface requirements**  
## **3.1 User interfaces**  

* Chat area: Conversation timeline; concise assistant replies; clear loading and error messages.

* Input: Single message box with submit; assists routing (list vs. apply).

* Apply flow UI:

    * Phase 1: Stepper that asks up to ~10 short questions (role, skills, preferences), supports “Skip”.

    * Phase 2: Form for contact info, résumé upload (PDF/DOCX/TXT), and display of ranked matches.

    * Application Kits: Buttons to generate and download.

    * Auto-apply (beta): Visible only if supported and configured; displays per-posting status.

* Results panel: Tabular/list with title, company, link; can filter by simple text (e.g., “Amazon”).

* Feedback: Spinners during network work; human-readable errors; “no results” guidance.

## **3.2 Hardware interfaces**  

None beyond standard user devices.

## **3.3 Software interfaces**  

* CSUSB CSE internships page (public): HTTP GET to retrieve HTML and parse links/labels.

* LLM provider (optional): Ollama HTTP API for chat completions.

* Playwright (Chromium): Headless automation for form-filling on Greenhouse/Lever.

* File parsers: PDF (pdfplumber), DOCX (python-docx).

## **3.4 Communications interfaces**  

* Protocols: HTTPS for external sites where available; HTTP to local Ollama container; WebSockets internal to Streamlit.

* Network: Typical broadband; no offline mode.

# **4. System features**  

Each feature includes behavioral requirements stated as “shall” statements. (IDs are for traceability.)

## **4.1 Feature A: Conversational query intake & routing**  

Description: Users enter free-text prompts. The system routes to listing (“internships”) or apply flow (“apply for internships”); otherwise answers general questions.

Priority: High

Stimulus/Response:

* On receiving “internships”, show current CSUSB listings.

* On receiving “apply for internships”, begin Phase-1 questionnaire.

* On general questions, provide answers (rule-based minimum; LLM if available).

Functional requirements:

* FR-A1: The system shall accept free-text chat input and trim/validate non-empty content.

* FR-A2: The system shall route to listing if the input indicates internship discovery intent.

* FR-A3: The system shall route to apply flow if the input indicates application intent.

* FR-A4: The system shall provide short rule-based responses if LLM is unavailable.

* FR-A5: The system shall display example prompts for first-time users.

## **4.2 Feature B: Internship discovery (CSUSB page)**  

Description: Fetch and display internship links from the official CSUSB CSE “Internships & Careers” page; allow simple keyword/company matching; prefer specific posting pages (avoid generic “careers” homepages).

Priority: High

Functional requirements:

* FR-B1: The system shall scrape and parse links from the CSUSB CSE internships page.

* FR-B2: The system shall filter out non-posting content (e.g., forms, handbooks, generic pages) using heuristics.

* FR-B3: The system shall display a list with title, company (inferred from host), and link.

* FR-B4: The system shall support basic text filters (e.g., “amazon”).

* FR-B5: The system shall show clear “no results” messaging and suggest alternatives.

## **4.3 Feature C: Apply flow — Phase 1 (questionnaire)**  

Description: A short, skippable interview to collect preferences (roles, skills, company, location, remote type, availability, etc.).

Priority: High

Functional requirements:

* FR-C1: The system shall ask up to ~10 concise questions; each answer can be submitted or skipped.

* FR-C2: The system shall store answers in session state and prefill Phase-2 defaults.

* FR-C3: The system shall allow returning to the greeting or listing at any time.

## **4.4 Feature D: Apply flow — Phase 2 (résumé, extraction, matching)**  

Description: User uploads résumé; the system extracts text, identifies roles/skills, merges with Phase-1 answers, and ranks internships.

Priority: High

Functional requirements:

* FR-D1: The system shall accept résumé uploads in PDF/DOCX/TXT.

* FR-D2: The system shall extract text and detect skills/roles using a fixed lexicon + hints (Phase-1 answers).

* FR-D3: The system shall compute a simple match score and rank postings.

* FR-D4: The system shall display top matches (e.g., up to 15).

* FR-D5: The system shall let users select postings for kit generation or auto-apply.

## **4.5 Feature E: Application Kits (email, cover, ATS, bullets)**  

Description: Generate a concise Application Kit tailored to the selected posting and the user profile.

Priority: Medium

Functional requirements:

* FR-E1: The system shall generate: (1) email subject, (2) email body (6–10 lines), (3) short cover note (≈90–130 words), (4) ATS keywords, and (5) 3–5 résumé bullets.

* FR-E2: If LLM is unavailable, the system shall provide a minimal fallback template and guidance.

* FR-E3: The system shall allow per-posting kit download (TXT).

## **4.6 Feature F: Auto-apply (beta, Greenhouse/Lever)**  

Description: For supported portals (Greenhouse/Lever), attempt form-filling (name, email, phone, résumé upload, cover note) and submit.

Priority: Medium

### Functional requirements:

* FR-F1: The system shall attempt auto-apply only for recognized Greenhouse/Lever links.

* FR-F2: The system shall upload the provided résumé and fill common fields where selectors are found.

* FR-F3: The system shall report a per-posting status (e.g., “submitted_or_attempted”, “manual_required”, “error: …”).

* FR-F4: The system shall not attempt automation on unsupported or prohibited portals; instead, present the link for manual submission.

* FR-F5: The system shall clearly state auto-apply is best-effort and may require manual completion depending on site behavior and terms.

## **4.7 Feature G: General Q&A**  

Description: Provide conversational answers. Works without LLM using rule-based responses; uses LLM for richer content if available.

Priority: Medium

Functional requirements:

* FR-G1: The system shall detect if an LLM endpoint is available.

* FR-G2: If unavailable, the system shall respond with short rule-based answers to common queries.

* FR-G3: If available, the system shall use the LLM for concise, helpful responses respecting the system prompt.

# **5. Other nonfunctional requirements**  
## **5.1 Performance**  

* Response time: ≤ 5 seconds for typical listing and kit requests under normal load; LLM generations may take longer depending on model size and hardware.

* Throughput: Suitable for course-scale demos; scale targets refined after pilot.

* Startup: Initial UI within 3 seconds; first scrape within ~2–4 seconds (network dependent).

## **5.2 Reliability and availability**  

* Availability: ≥ 99.0% during normal demo hours (informal target).

* Error handling: Human-readable errors; no sensitive details.

* Recovery: Retry on transient network failures; safe fallbacks when LLM is down.

## **5.3 Security and privacy**  

* Transport: HTTPS to external sites where available; container-internal HTTP for Ollama.

* Data: Process résumés in memory; store only what’s needed for the session; do not retain personal data by default.

* Authorization: No user accounts required; users control their own résumé uploads.

* Compliance: Align with university policies (e.g., FERPA awareness); avoid storing sensitive information.

## **5.4 Usability and accessibility**  

* Accessibility: Strive for WCAG 2.1 AA (contrast, keyboard navigation, screen reader labels).

* Learnability: First-time users can proceed with provided examples and inline tips.

## **5.5 Maintainability and extensibility**  

* Modularity: Separate concerns (scraping, matching, LLM, auto-apply).

* Docs: Keep README, quick start, and known issues current.

* Configurability: Environment variables for model name, LLM host, rate limits, and feature flags.

## **5.6 Portability and compatibility**  

* Platforms: Modern desktop browsers; mobile where feasible.

* Deployments: Local venv, Docker Compose, GitHub Codespaces, or cloud VM.

* Interoperability: Clear boundaries for LLM (Ollama), scraping, and automation.

## **5.7 Business rules**  

* Prefer CSUSB posting pages over generic career sites; omit obvious non-postings (forms, handbooks).

* Avoid fabricating links or deadlines; show source URLs transparently.

* Clearly signal when automation is unsupported and require manual apply.

* Respect external site terms and robots policies; rate-limit user actions (e.g., 10 queries/min in UI).

# **6. Legal, regulatory, and compliance**  

* Licensing: Ensure compatible licenses for open-source dependencies and LLM models.

* Portal terms: Use automation only where allowed; discontinue if prohibited.

* Privacy: Treat résumé content as confidential; minimize retention; disclose processing in UI.

* Accessibility: Aim to meet institutional accessibility requirements; provide reasonable accommodations.

## Appendix A: Glossary

* Application Kit: A ready-to-send package (email subject/body, short cover, ATS keywords, résumé bullets).

* Auto-apply: Best-effort form-filling and submission for supported portals using headless browser automation.

* Greenhouse/Lever: Popular applicant tracking systems (ATS) used by employers.

* LLM (Large Language Model): Model that generates or refines text (e.g., via Ollama).

* Match score: Heuristic ranking combining roles, skills, and preferences against posting text.

## Appendix B: Analysis models (optional)

* User flow:
* Greet → (a) “internships” → List → Open links
* or → (b) “apply for internships” → Phase-1 Qs → Résumé → Rank → Kits → Auto-apply/Manual apply

* Context diagram: User ↔ App (UI) ↔ Scraper (CSUSB) / LLM (optional) / Playwright (auto-apply).

## Appendix C: To-be-determined (TBD) list

* TBD-1: Finalize the exact heuristics for “specific posting” vs. generic career pages.

* TBD-2: Determine final lexicon and thresholds for matching/scoring.

* TBD-3: Confirm auto-apply scope and guardrails per portal terms.

* TBD-4: Decide on optional persistence (e.g., saving selected postings) and retention policy.

* TBD-5: Establish concrete performance targets after pilot testing.

## Change log

* 1.0 (Baseline): Finalized pre-implementation SRS aligned to class project features (listing, interview, résumé parsing, ranking, kits, auto-apply, Q&A).

* 0.2 (Tailored Draft): Expanded interfaces and constraints; added auto-apply guardrails and rule-based fallback behavior.

* 0.1 (Draft): Initial outline created based on team objectives and course expectations.