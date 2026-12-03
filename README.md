InternHunt

Upload a resume, get an ATS score, a predicted career domain, skill gaps, course suggestions, live internship listings, and a resume-aware AI career assistant, all in one Streamlit app.

InternHunt is an AI-powered resume intelligence platform built with Streamlit, scikit-learn, spaCy, Google Gemini, and PostgreSQL. It targets a problem most students run into: a well-written resume still gets filtered out, and nobody tells them why or what to change.

Python Streamlit PostgreSQL scikit-learn Gemini AI Show Image Version

Live App · GitHub · Portfolio

Table of Contents
Overview
At a Glance
Technology Stack
Application Walkthrough
Core Features
System Workflow
Implementation Details
Machine Learning Pipeline
ATS Scoring Model
Job Sources
Admin Dashboard
Database
Design
Engineering Challenges
Known Limitations
Installation
Project Structure
Roadmap
About the Developer
Overview

Most students don't know why their resume gets filtered out, which skills they are missing, or where to look for opportunities that fit their current profile. InternHunt is built around those three problems.

When a candidate uploads a PDF resume, the app:

Extracts text and structured details (name, email, phone, LinkedIn, GitHub) with a PDF reader and regex/heuristic parsing
Falls back to Gemini-based OCR when the PDF is scanned or has almost no extractable text
Detects technical skills with a spaCy phrase matcher plus fuzzy matching
Predicts the most relevant career domain with a TF-IDF + MLP classifier, with High / Medium / Low confidence labels
Scores ATS readiness out of 100 across five weighted factors, with section-level penalties
Flags missing skills for the predicted domain and recommends courses
Pulls live internship listings from multiple APIs and scrapers
Opens a Gemini-powered career assistant that has the parsed resume as context

For admins and recruiters, each submission is logged to a database and shown in a password-protected dashboard with charts and a candidate registry that can be exported as CSV.

At a Glance
	
Career model	TF-IDF (2,500 features) + MLP (128 → 64), 25 classes
Hold-out accuracy	85.3% on a 20% split of 166 deduplicated resumes
Cross-validation	3-fold stratified, weighted F1 81.7% ± 0.85%
Skill vocabulary	~150 skills and aliases, matched with spaCy PhraseMatcher
ATS score	5 weighted factors + section penalties, out of 100
Job sources	5: Jooble, Remotive (APIs); Internshala, GitHub, RemoteOK (scrapers)
AI assistant	Google Gemini via the google-genai SDK
Database	Neon PostgreSQL (production), MySQL (local), or none

The training set is small (166 samples across 25 classes), so treat the accuracy figures as a proof of concept rather than a production benchmark. See Known Limitations.

Technology Stack
Layer	Tools
Application	Streamlit, Python 3.11+
UI / Styling	Custom HTML and CSS injected through st.markdown, Plotly
PDF and NLP	pypdf, spaCy (en_core_web_sm), fuzzywuzzy, NLTK
ML	scikit-learn (TF-IDF + MLPClassifier), joblib
AI	Google Gemini via google-genai
Database	Neon PostgreSQL (psycopg2), MySQL fallback (pymysql)
Deployment	Streamlit Community Cloud, Vercel (landing page)
Application Walkthrough
1 · Landing Page

Landing Page

Public landing page introducing InternHunt and its workflow.

2 · Application Home

Main App

Main Streamlit interface where candidates begin.

3 · Resume Upload

Resume Upload

Custom drag-and-drop upload area built with HTML/CSS (PDF only).

4 · Resume Analysis

Resume Analysis

Name, contact details, and document metadata extracted right after upload.

5 · Skills Analysis

Skills Extracted

Detected skills grouped into categories such as Languages, Frontend, Backend, Data/ML, Databases, and Cloud/DevOps.

6 · AI Profile Summary

AI Profile

Summary of strengths, experience level, and career direction.

7 · ATS Performance

ATS Dashboard

ATS score with a per-factor breakdown and improvement suggestions.

8 · Career Prediction and Skill Gap

Suggestions

Predicted domain (top 3, with confidence labels) and the skills still missing for it.

9 · Course Recommendations

Courses

Courses from a curated catalog for the predicted domain.

10 · Internship Opportunities

Job Search 1 Job Search 2

Listings aggregated from multiple sources, searchable and filterable.

11 · AI Career Assistant

AI Chatbot

Gemini assistant that answers career questions using the parsed resume as context.

12 · Admin Login

Admin Login

Password-protected admin portal (password comes from ADMIN_PASSWORD).

13 · Analytics Dashboard

Admin Dashboard 1 Admin Dashboard 2

Plotly charts and a database-backed candidate registry.

Core Features
Resume Analysis
PDF parsing: text is extracted with pypdf, whitespace is normalized, and each page is handled separately so one bad page does not break the whole file.
OCR fallback: if fewer than 50 words are extracted (scanned or image-only PDF), the PDF is sent to Gemini to recover the text.
Contact extraction: email, phone, LinkedIn, and GitHub via regex; name via heuristics on the first lines, skipping contact and header lines.
Skill extraction: finds the Skills section first, then runs a spaCy PhraseMatcher and fuzzy matching (similarity threshold 80) on it. Aliases such as k8s → Kubernetes and reactjs → React are normalized. If no skills section is found, it falls back to detecting programming languages only.
ATS scoring: 100-point score with five weighted factors and penalties for missing sections (see ATS Scoring Model).
Career prediction: top-3 domains with probabilities and High / Medium / Low labels.
Career Guidance
Skill gap: compares detected skills with an expected skill list for the predicted domain and surfaces what is missing. Seven domains have a dedicated list; others fall back to a general software-developer list.
Courses: served from Courses.py (Coursera, Udemy, freeCodeCamp, YouTube, and others), mapped from the predicted domain.
Internship matching: queries use the candidate's top detected skills, and results can be filtered by keyword, location, and source.
AI Assistant
A Gemini chat assistant (streaming supported) with a friendly-mentor system prompt.
A context block is built from the parsed resume (name, email, experience level, skills, and any education, work experience, or project entries available) and passed with each chat turn. The user can toggle the context on or off.
Suggested questions are generated from the resume.
Recruiter and Admin
Candidate registry: name, email, score, timestamp, page count, predicted field, experience level, detected skills, recommended skills, and recommended courses.
Analytics: pie chart of predicted fields, bar chart of skills, and area chart of ATS score distribution.
CSV export of the registry.
System Workflow

System Workflow Diagram

1. Upload. The candidate uploads a PDF. Each upload gets a resume ID (path plus file size) so a re-run on the same file does not re-parse it.

2. Text extraction. pypdf reads every page. If the result has fewer than 50 words, Gemini OCR is attempted.

3. Parsing. Contact details are extracted with regex, the name with heuristics, and skills with the section-aware spaCy and fuzzy matcher.

4. Career prediction. The cleaned text (HTML tags, URLs, and non-ASCII characters removed, whitespace collapsed) is vectorized by TF-IDF and passed to the MLP. The top 3 classes are returned with probabilities and a fuzzy confidence label.

5. ATS evaluation. Five factors are scored and combined, then section penalties and a scanned-PDF cap are applied.

6. Skill gap and courses. Missing skills are computed for the predicted domain and matching courses are listed.

7. Internship discovery. Jooble and Remotive are queried through their APIs, and Internshala, GitHub, and RemoteOK are scraped, in parallel. Results are deduplicated by URL. A failing source is skipped without breaking the others.

8. Database logging. If the resume has a name and an email, the profile is saved once per upload (guarded by a session key to avoid duplicates on Streamlit reruns). If no database is configured, this step is skipped.

9. AI assistant. The chat session starts with the parsed resume as context.

Implementation Details
Resume Parser (resume_parser.py)

ResumeParser loads the spaCy model once (cached) and builds a PhraseMatcher from the skill vocabulary defined in _get_valid_skills(), together with an alias map. Skills sections are located by heading detection, so the parser tolerates different resume layouts.

ATS Engine (utils.py)

AnalyticsUtils.calculate_resume_score_breakdown() combines helper analyzers for content, formatting, keywords (including role alignment), experience impact, and readability. It also generates feedback text and up to 10 improvement suggestions.

Career Model Inference (App.py)

load_resume_classifier() loads the .pkl (a dict holding the sklearn Pipeline plus metadata) and is cached with st.cache_resource. predict_resume_category() returns the top class and the top 3 with fuzzy_label():

Probability	Label
> 0.70	High
0.40 to 0.70	Medium
< 0.40	Low

The saved model's metadata records training_mode = deduplicated_full_resume, so the full cleaned resume text is used at inference.

Job Aggregation

api_services.py contains the Jooble and Remotive clients and an Internshala scraper. job_scrapers.py contains the Internshala, GitHub, and RemoteOK scrapers, and scrape_all() merges and deduplicates them. App.py runs the sources in parallel with a thread pool.

AI Assistant (chat_service.py)

Uses the google-genai client. The model name is read from GEMINI_MODEL (environment or Streamlit secrets) and defaults to gemini-1.5-flash if unset. The module also provides the OCR helper, health check, suggested questions, and personalized suggestions.

Database (database.py)

DatabaseManager connects to PostgreSQL when DATABASE_URL is set, otherwise to MySQL when DB_* variables are set, otherwise it runs without persistence. Tables are created on first connection.

Machine Learning Pipeline

The classifier maps resume text to one of 25 categories.

Resume Text
    ↓
TfidfVectorizer  (2500 features, unigrams + bigrams, English stop words)
    ↓
MLPClassifier    (128 → 64 hidden units, ReLU, Adam, alpha=0.1)
    ↓
Class probabilities (25 categories)
    ↓
Top-3 predictions + High / Medium / Low confidence label

Training data: UpdatedResumeDataSet.csv, 166 deduplicated samples. The file is not included in the repository (CSV files are git-ignored), so place it in the project root before retraining. Deduplication prevents identical resumes from inflating hold-out accuracy.

The 25 classes

Advocate, Arts, Automation Testing, Blockchain, Business Analyst, Civil Engineer, Data Science, Database, DevOps Engineer, DotNet Developer, ETL Developer, Electrical Engineering, HR, Hadoop, Health and fitness, Java Developer, Mechanical Engineer, Network Security Engineer, Operations Manager, PMO, Python Developer, SAP Developer, Sales, Testing, Web Designing.

Model configuration
python
Pipeline([
    ("tfidf", TfidfVectorizer(
        max_features=2500, ngram_range=(1, 2),
        min_df=1, max_df=0.95,
        stop_words="english", lowercase=True,
    )),
    ("clf", MLPClassifier(
        hidden_layer_sizes=(128, 64), activation="relu",
        solver="adam", alpha=0.1, learning_rate_init=0.001,
        max_iter=1000, early_stopping=False,
        n_iter_no_change=20, random_state=42,
    )),
])
Evaluation
Metric	Score
Hold-out accuracy (20% split)	85.29%
Hold-out weighted F1	81.88%
Cross-validation weighted F1 (3-fold stratified)	81.69% ± 0.85%

Artifact: resume_classifier_v3_skills_mlp.pkl (about 10 MB).

Retrain:

bash
python soft_skill_role_trainer.py
ATS Scoring Model

The score is a transparent heuristic, not a reverse-engineered commercial ATS. It is designed to be explainable.

Factor	Max points
Content quality	50
Keyword relevance (incl. role alignment)	20
Formatting	15
Experience impact	10
Readability	5

Penalties are then subtracted:

Condition	Penalty
No Experience section	−25 (−10 if the resume looks like a student's with Education/Projects)
No Skills section	−15
No Summary / Objective	−5

Scanned-PDF cap: if the text has under 100 words, the total is capped at 40 and the user is advised to upload a text-searchable PDF.

Missing sections are also listed explicitly as weak areas with suggestions, so the user sees what to fix.

Job Sources
Source	Method	Notes
Jooble	REST API	Needs JOOBLE_API_KEY
Remotive	REST API	Public endpoint, global remote roles
Internshala	HTML scraper	India-focused internships
GitHub	HTML scraper	Hiring and internship related repositories
RemoteOK	Scraper	Remote roles

If a source is unavailable or its page layout changes, it is skipped and the others still return results.

Admin Dashboard

Select Admin in the sidebar and enter the password set in ADMIN_PASSWORD. If the variable is not set, the portal stays locked and shows setup instructions.

System Analytics: predicted-field pie chart, skills bar chart, and ATS score area chart.
Candidate Registry: all submissions from the database, with CSV download.
Database
Database	Environment	Driver
Neon PostgreSQL	Production	psycopg2 via DATABASE_URL
MySQL	Local development	pymysql via DB_* variables
None	No config	App runs without saving data
Schema
sql
CREATE TABLE IF NOT EXISTS user_data (
    ID                  SERIAL PRIMARY KEY,
    Name                VARCHAR(500) NOT NULL,
    Email_ID            VARCHAR(500) NOT NULL,
    resume_score        VARCHAR(8)   NOT NULL,
    Timestamp           VARCHAR(50)  NOT NULL,
    Page_no             VARCHAR(5)   NOT NULL,
    Predicted_Field     TEXT         NOT NULL,
    User_level          TEXT         NOT NULL,
    Actual_skills       TEXT         NOT NULL,
    Recommended_skills  TEXT         NOT NULL,
    Recommended_courses TEXT         NOT NULL
);

(The MySQL variant uses the equivalent MySQL syntax.)

Design

The default Streamlit look is replaced with a custom dark interface (theme in .streamlit/config.toml, styling in styles.py).

Dark palette with low-contrast borders to reduce eye strain and keep the focus on data.
Glass-style cards with translucent backgrounds.
Clear hierarchy: score, prediction, and warnings sit in highlighted containers so results can be scanned quickly.
Subtle hover effects on cards and buttons.
Nevera typeface for headings.
Engineering Challenges

An explainable ATS score without proprietary logic. Real ATS systems are closed. The score uses five independent, documented factors plus explicit section penalties, so every point can be explained to the candidate.

Skill extraction across unstructured resumes. The parser locates the Skills section first, then combines exact phrase matching, list-separator tokenization, and fuzzy matching, with alias and version-suffix normalization.

Scanned PDFs. Plain text extraction returns nothing for image-only PDFs, so the parser detects very low word counts and recovers the text through Gemini OCR.

Aggregating heterogeneous job sources. Two APIs and three scrapers have different formats and failure modes. They run in parallel, each wrapped in error handling, and results are deduplicated by URL.

A custom dark UI inside Streamlit. The whole visual layer is injected as HTML and CSS through st.markdown(..., unsafe_allow_html=True) with targeted selectors.

Dual database support. DatabaseManager selects PostgreSQL or MySQL at runtime and degrades gracefully to no persistence.

Streamlit reruns. Session state is used to avoid re-parsing the same resume and to insert each upload into the database only once.

Known Limitations
The classifier is trained on 166 samples, so accuracy figures are indicative only. Confidence labels (High / Medium / Low) are there to show uncertainty.
Some class names come from the public dataset (for example Advocate, Arts, Sales), so the model is not limited to software roles.
The ATS score is a heuristic and may differ from any specific employer's system.
Scrapers depend on third-party page layouts and may need updates when those change.
Only PDF uploads are supported.
App.py is a large single file (about 5,000 lines); splitting it into modules is on the roadmap.
Skill-gap lists are predefined for a handful of domains; other domains use a general fallback list.
Installation
Prerequisites
Python 3.11 or newer
A Google Gemini API key (optional; without it the chatbot and OCR fallback are limited)
A Neon PostgreSQL connection string or a local MySQL instance (optional; without it nothing is saved)
Setup

1. Clone

bash
git clone https://github.com/SujalSinghal123/InternHunt.git
cd InternHunt

2. Create a virtual environment

bash
python -m venv venv
source venv/bin/activate        # macOS / Linux
venv\Scripts\activate           # Windows

3. Install dependencies

bash
pip install -r requirements.txt

This also installs the spaCy model en_core_web_sm. NLTK data (stopwords, punkt, wordnet, tagger) is downloaded automatically on first run.

4. Configure environment variables

Copy .env.example to .env and fill it in:

env
# Database (choose one)
DATABASE_URL=postgresql://user:password@host.neon.tech/dbname?sslmode=require
# or MySQL:
# DB_HOST=localhost
# DB_PORT=3306
# DB_USER=root
# DB_PASSWORD=your_password
# DB_NAME=internhunt

# Gemini
GEMINI_API_KEY=your_gemini_api_key_here
GEMINI_MODEL=gemini-2.5-flash

# Admin portal
ADMIN_PASSWORD=your_admin_password_here

# Job APIs (optional)
JOOBLE_API_KEY=your_jooble_api_key_here
ADZUNA_APP_ID=your_adzuna_app_id_here
ADZUNA_API_KEY=your_adzuna_api_key_here
ADZUNA_COUNTRY=in

On Streamlit Cloud, put GEMINI_API_KEY, GEMINI_MODEL, and DATABASE_URL in the app's secrets instead (see .streamlit/secrets.toml.example). Never commit real keys.

5. Run

bash
streamlit run App.py

Open http://localhost:8501.

Project Structure
InternHunt/
│
├── Core Application
│   ├── App.py                  # Main entry: UI, user/admin modes, ML inference, job display
│   ├── resume_parser.py        # PDF reading, contact/name/skill extraction, skill vocabulary
│   ├── utils.py                # ATS scoring engine and shared helpers
│   ├── chat_service.py         # Gemini chat, resume context, OCR fallback, suggestions
│   └── styles.py               # Custom CSS theming
│
├── Machine Learning
│   ├── resume_classifier_v3_skills_mlp.pkl   # Trained TF-IDF + MLP pipeline (~10 MB)
│   ├── soft_skill_role_trainer.py            # Training and evaluation script
│   └── ResumeClassification_Model.ipynb      # Exploration notebook
│       (UpdatedResumeDataSet.csv is needed for retraining but is not committed)
│
├── Data & Integrations
│   ├── Courses.py              # Course catalog by domain
│   ├── database.py             # PostgreSQL / MySQL manager
│   ├── api_services.py         # Jooble, Remotive, Internshala clients
│   ├── job_scrapers.py         # Internshala, GitHub, RemoteOK scrapers
│   └── seed_database.py        # Seed the database with sample data
│
├── Configuration
│   ├── config.py               # Env/secrets configuration and validation
│   ├── error_handler.py        # Centralized error handling
│   ├── requirements.txt
│   ├── .env.example
│   ├── .gitignore
│   └── .streamlit/
│       ├── config.toml         # Theme and server settings
│       └── secrets.toml.example
│
└── Assets & Docs
    ├── screenshots/            # README images
    ├── nevera_font/            # Nevera typeface
    ├── Uploaded_Resumes/       # Runtime upload directory
    ├── README.md
    ├── LICENSE
    └── PRIVACY.md
Roadmap
Near-term
[ ] Resume version history and score comparison across uploads
[ ] DOCX support
[ ] Split App.py into modules/pages
Medium-term
[ ] More job sources (LinkedIn, Indeed)
[ ] OAuth-based admin authentication
[ ] Docker image for self-hosting
[ ] Larger training dataset and more relevant tech-role classes
Long-term
[ ] Interview question generation based on role and skill gaps
[ ] Multi-language resume support
Contributing
bash
git clone https://github.com/your-username/InternHunt.git
git checkout -b feature/your-change
git commit -m "Add: brief description"
git push origin feature/your-change

Then open a pull request.

Good places to start

New job source: follow the pattern in job_scrapers.py or api_services.py
Model improvements: soft_skill_role_trainer.py and the notebook
Skill vocabulary: _get_valid_skills() in resume_parser.py
ATS logic: AnalyticsUtils in utils.py
UI: styles.py
About the Developer

Sujal Singhal

InternHunt started as a way to understand what ATS systems evaluate and whether an ML pipeline could give students specific, useful resume feedback. It grew into a full application covering NLP, classification, a custom scoring engine, multi-source job aggregation, database persistence, and a Gemini-powered assistant.

GitHub: @SujalSinghal123
Portfolio: portfolio-sujal
LinkedIn: linkedin.com/in/sujal-singhal-29ss
Email: singhalsujal1234@gmail.com
Acknowledgments
Based on the open-source InternHunt project
Google Gemini, Streamlit, scikit-learn, spaCy, and Neon
Remotive and Jooble for job data APIs
<div align="center">

If this project was useful, consider giving it a ⭐

</div>
