<div align="center"> <img src="./screenshots/banner.png" alt="InternHunt banner" width="100%"/>
🎯 InternHunt
Know exactly why your resume gets rejected, and what to fix.

Upload a PDF resume and get an explainable ATS score, a predicted career domain, missing skills, course suggestions, live internships, and a resume-aware AI mentor, all in one app.

<br/>

<a href="https://sujal-internhunt.streamlit.app/"><img src="https://img.shields.io/badge/%F0%9F%9A%80%20Try%20the%20Live%20Demo-sujal--internhunt.streamlit.app-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Live demo"/></a>

<br/>

Python Streamlit scikit-learn spaCy Gemini PostgreSQL Show Image

🚀 Live App  ·  💻 GitHub  ·  🌐 Portfolio

</div>
📑 Table of Contents
Overview
Try It in 60 Seconds
Features
Application Walkthrough
How It Works
Tech Stack
Quick Start
Machine Learning Pipeline
ATS Scoring Model
Job Sources
Admin Dashboard
Database
Configuration
Deployment
Project Structure
Engineering Challenges
Known Limitations
Troubleshooting
Roadmap
Contributing
Privacy
License and Credits
About the Developer
💡 Overview

Most students don't know why their resume gets filtered out, which skills they are missing, or where to apply. InternHunt answers all three in a single flow.

Question a student asks	What InternHunt does
"Why was my resume rejected?"	Gives an explainable ATS score with a per-factor breakdown and concrete suggestions
"What am I missing?"	Predicts your career domain and lists the skills you still lack for it
"Where do I apply?"	Pulls live internships and jobs, filtered by your predicted domain and skills
"What should I do next?"	Recommends courses and opens a chat with an AI mentor that has read your resume

For recruiters and admins, every analysis is logged and shown in a password-protected dashboard with charts and a candidate registry.

At a glance
	
Input	A PDF resume (up to 50 MB)
Career model	TF-IDF + MLP over 25 classes, 85.29% hold-out accuracy
ATS score	100 points, 5 weighted factors, 3 explicit penalties
Active job sources	Jooble, Remotive, Internshala
AI layer	Google Gemini for the mentor chat, suggestions, and OCR fallback
Storage	Neon PostgreSQL (or MySQL locally), optional
⚡ Try It in 60 Seconds
Open the live app. If it has been idle, give it a few seconds to wake up.
Upload any text-based PDF resume.
Read your ATS score and the strong and weak areas.
Check the top-3 predicted domains and the skills you are missing.
Browse matching internships, then ask the AI mentor what to improve first.

🔒 Don't want to upload a personal resume to a public demo? Run it locally with the Quick Start. Everything works offline from a database point of view, since the database is optional.

✨ Features
📄 Resume Intelligence
PDF parsing with pypdf, page by page, so one bad page doesn't break the file
Gemini OCR fallback for scanned or image-only PDFs (triggered when fewer than 50 words are extracted)
Contact extraction: email, phone, LinkedIn, GitHub (regex) and name (heuristics on the top lines)
Skill extraction: finds the Skills section, then applies a spaCy PhraseMatcher plus fuzzy matching, with alias normalization (k8s → Kubernetes, reactjs → React)
🧠 Career Prediction
TF-IDF + MLP classifier over 25 categories
Top-3 predictions with probabilities
Fuzzy confidence labels (High / Medium / Low) instead of a bare percentage
📊 ATS Scoring
100-point score across 5 weighted factors
Section penalties for a missing Experience, Skills, or Summary section, plus a cap for scanned-like PDFs
Strong areas, weak areas, and up to 10 improvement suggestions
🎓 Career Guidance
Skill gap for the predicted domain
Course recommendations from a curated catalog (Coursera, Udemy, freeCodeCamp, YouTube, and more)
Internship search by detected skills or your own keywords, with location filtering
🤖 AI Career Mentor
Gemini assistant with streaming support and a friendly-mentor prompt
Parsed resume passed as context, with a toggle to turn context on or off
Suggested questions generated from your resume
🛠 Admin and Recruiter View
Password-protected portal
Pie, bar, and area charts (predicted fields, skills, ATS score distribution)
Candidate registry with CSV export
🖼 Application Walkthrough
<details open> <summary><b>Landing and Upload</b></summary>
Landing Page	Application Home
Landing Page	Main App

Resume upload: a custom drag-and-drop area built with HTML and CSS (PDF only).

Resume Upload

</details> <details> <summary><b>Resume Analysis</b></summary>

Parsed details: name, contact info, and document metadata, shown right after upload.

Resume Analysis

Skills: grouped into Languages, Frontend, Backend, Data/ML, Databases, Cloud/DevOps, and more.

Skills Extracted

AI profile summary: strengths, experience level, and career direction.

AI Profile

</details> <details> <summary><b>ATS, Career Prediction, and Courses</b></summary>

ATS performance: total score with a per-factor breakdown.

ATS Dashboard

Career prediction and skill gap: top-3 domains with confidence labels and the skills still missing.

Suggestions

Course recommendations

Courses

</details> <details> <summary><b>Internships and AI Assistant</b></summary>

Internship opportunities

Job Search 1 Job Search 2

AI career assistant

AI Chatbot

</details> <details> <summary><b>Admin Portal</b></summary>
Admin Login	Analytics
Admin Login	Admin Dashboard 1

Admin Dashboard 2

</details>
⚙️ How It Works
fewer than 50 words
📤 Upload PDF
📄 Extract text with pypdf
🔮 Gemini OCR fallback
🔎 Parse name, contacts,skills
🧠 TF-IDF + MLP: top-3career domains
📊 ATS scoring engine
🎯 Skill gap + courses
💼 Internship search
🤖 Gemini mentor withresume context
🗄 Database
📈 Admin dashboard

System Workflow Diagram

Step by step
Upload. The PDF is saved and given a resume ID (path plus file size), so Streamlit reruns on the same file don't re-parse it.
Text extraction. pypdf reads every page. A very low word count triggers Gemini OCR.
Parsing. Regex for contacts, heuristics for the name, and a section-aware matcher for skills.
Career prediction. The cleaned text (HTML tags, URLs, and non-ASCII characters removed) goes through TF-IDF and the MLP. The top 3 classes come back with probabilities and confidence labels.
ATS evaluation. Five factors are scored, then penalties and the scanned-PDF cap are applied.
Skill gap and courses. Skills expected for the predicted domain but absent from the resume are flagged, and matching courses are listed.
Internship discovery. Jooble, Internshala, and Remotive are queried in parallel, then filtered by the predicted category. A failing source is skipped, and results are cached in session state.
Database logging. If the resume has a name and an email, the profile is saved once per upload. With no database configured, this step is skipped.
AI mentor. The chat starts with the parsed resume as context.
🧰 Tech Stack
Layer	Technology
Frontend / app framework	Streamlit with custom HTML and CSS theming (styles.py), Plotly charts
PDF and text	pypdf, regex, NLTK
NLP	spaCy (en_core_web_sm, PhraseMatcher), fuzzywuzzy
Machine learning	scikit-learn (TfidfVectorizer, MLPClassifier), pandas, NumPy, joblib
Generative AI	Google Gemini via google-genai
Data sources	Jooble API, Remotive API, Internshala scraper (BeautifulSoup, lxml)
Database	Neon PostgreSQL (psycopg2), MySQL fallback (pymysql)
Hosting	Streamlit Community Cloud
🚀 Quick Start
bash
# 1. Clone
git clone https://github.com/SujalSinghal123/InternHunt.git
cd InternHunt

# 2. Virtual environment
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate

# 3. Install (also installs the spaCy model en_core_web_sm)
pip install -r requirements.txt

# 4. Configure
cp .env.example .env              # then edit .env (see Configuration)

# 5. Run
streamlit run App.py

Open http://localhost:8501.

Minimum setup: the app starts even with an empty .env. Without a Gemini key the chatbot and OCR are limited, without a database nothing is saved, and without ADMIN_PASSWORD the admin portal stays locked. NLTK data downloads automatically on first run.

📦 The first install is large because requirements.txt pulls in several heavy libraries. Use a fresh virtual environment.

🧠 Machine Learning Pipeline
Resume text
    ↓
TfidfVectorizer   (2,500 features · unigrams + bigrams · English stop words)
    ↓
MLPClassifier     (128 → 64 hidden units · ReLU · Adam · alpha = 0.1)
    ↓
Probabilities over 25 classes
    ↓
Top-3 predictions + High / Medium / Low label
Confidence labels

Instead of showing a crisp number only, each probability is mapped to a linguistic label:

Probability	Label	Meaning
> 0.70	High	Dominant, confident prediction
0.40 to 0.70	Medium	Overlap zone; treat as an alternative role
< 0.40	Low	Weak secondary signal
The 25 classes

Advocate · Arts · Automation Testing · Blockchain · Business Analyst · Civil Engineer · Data Science · Database · DevOps Engineer · DotNet Developer · ETL Developer · Electrical Engineering · HR · Hadoop · Health and fitness · Java Developer · Mechanical Engineer · Network Security Engineer · Operations Manager · PMO · Python Developer · SAP Developer · Sales · Testing · Web Designing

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
Cross-validation weighted F1 (3-fold, stratified)	81.69% ± 0.85%
Data: UpdatedResumeDataSet.csv, 166 deduplicated samples. Deduplication stops identical resumes from inflating hold-out accuracy. The CSV is git-ignored, so add it to the project root before retraining.
Artifact: resume_classifier_v3_skills_mlp.pkl (about 10 MB), a dict holding the sklearn pipeline plus metadata. It is loaded once and cached.
Inference input: the saved metadata records training_mode = deduplicated_full_resume, so the full cleaned resume text is used.
bash
python soft_skill_role_trainer.py   # retrain

⚠️ With only 166 samples the metrics are indicative, not production-grade. See Known Limitations.

📊 ATS Scoring Model

The score is a transparent heuristic, not a reverse-engineered commercial ATS, so every point can be explained to the candidate.

Factor	Max points
Content quality	50
Keyword relevance (including role alignment)	20
Formatting	15
Experience impact	10
Readability	5

Penalties are subtracted from the sum:

Condition	Penalty
No Experience section	−25 (−10 if the resume looks like a student's, with Education or Projects)
No Skills section	−15
No Summary / Objective	−5

Scanned-PDF cap: with under 100 words, the total is capped at 40 and the user is advised to upload a text-searchable PDF.

Section detection looks for Summary, Experience, Education, Skills, Projects, and Certifications. Missing ones show up as weak areas with suggestions.

💼 Job Sources
Source	Method	Notes
Jooble	REST API	Needs JOOBLE_API_KEY
Remotive	REST API	Public endpoint, global remote roles
Internshala	HTML scraper	India-focused internships

These three run in parallel through a thread pool. Results are filtered by the predicted category, cached in session state, and each source is wrapped in error handling so one failure doesn't break the page. If Internshala returns nothing for the query, broader fallback searches run.

<details> <summary><b>Extra scrapers included in the codebase</b></summary>

job_scrapers.py also contains scrapers for GitHub (hiring and internship repositories) and RemoteOK, plus a scrape_all() aggregator that deduplicates by URL. They are included for extension but are not wired into the current UI flow. See the Roadmap.

</details>
🛡 Admin Dashboard

Choose Admin in the sidebar and enter the password from ADMIN_PASSWORD. If the variable isn't set, the portal stays locked and shows setup instructions.

Tab	Contents
System Analytics	Predicted-field pie chart, skills bar chart, ATS score area chart
Candidate Registry	All saved submissions, with CSV download
🗄 Database
Database	Used when	Driver
Neon PostgreSQL	DATABASE_URL is set	psycopg2
MySQL	DB_* variables are set	pymysql
None	Nothing configured	App runs without saving data

Tables are created automatically on first connection.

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

(The MySQL variant uses equivalent MySQL syntax.)

🔧 Configuration

Copy .env.example to .env. On Streamlit Cloud, put GEMINI_API_KEY, GEMINI_MODEL, and DATABASE_URL in the app's Secrets instead (see .streamlit/secrets.toml.example).

Variable	Required	Purpose
DATABASE_URL	No	PostgreSQL / Neon connection string (preferred)
DB_HOST, DB_PORT, DB_USER, DB_PASSWORD, DB_NAME	No	MySQL fallback for local development
CA_CERT_PATH	No	Optional SSL CA file for MySQL
GEMINI_API_KEY	No	Enables the chatbot, suggestions, and OCR fallback
GEMINI_MODEL	No	Gemini model name. .env.example uses gemini-2.5-flash; if unset, the code falls back to a Gemini 1.5 model
ADMIN_PASSWORD	For admin	Unlocks the admin portal
JOOBLE_API_KEY	No	Enables Jooble job results
ADZUNA_APP_ID, ADZUNA_API_KEY, ADZUNA_COUNTRY	No	Defined in config.py for future use; not used by the current job flow

🔐 Never commit .env or real API keys. Only .env.example belongs in the repository.

The upload limit (50 MB), dark theme, and disabled usage stats are set in .streamlit/config.toml.

☁️ Deployment

The live demo runs on Streamlit Community Cloud.

Push the repository to GitHub (the .pkl model file is about 10 MB, which is within GitHub's limits).
On share.streamlit.io, create a new app pointing to App.py.
Open Settings → Secrets and paste the values from .streamlit/secrets.toml.example with your real keys.
Deploy. Free apps go to sleep when idle and wake on the next visit.
📁 Project Structure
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
│       (UpdatedResumeDataSet.csv is required for retraining but is not committed)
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
🧩 Engineering Challenges
Challenge	Approach
An explainable ATS score with no access to proprietary ATS logic	Five independent, documented factors plus explicit section penalties
Skill extraction across unstructured resumes	Locate the Skills section, then combine phrase matching, list-separator tokenization, and fuzzy matching, with alias and version-suffix normalization
Scanned PDFs return no text	Detect very low word counts and recover the text through Gemini OCR
Job sources with different formats and failure modes	Parallel fetching, per-source error handling, category filtering, and fallback searches
A custom dark UI inside Streamlit	HTML and CSS injected via st.markdown(..., unsafe_allow_html=True) with targeted selectors
PostgreSQL in production, MySQL locally	DatabaseManager picks the backend at runtime and degrades to no persistence
Streamlit reruns the script on every interaction	Session state avoids re-parsing the same resume and inserts each upload only once
⚠️ Known Limitations
The classifier is trained on 166 samples. Metrics are indicative, and the confidence labels exist to make uncertainty visible.
Some classes come from the public dataset (for example Advocate, Arts, Sales), so the model isn't limited to tech roles.
The ATS score is a heuristic and may differ from any specific employer's system.
Scrapers depend on third-party page layouts and may need updates when those change.
Only PDF uploads are supported.
Skill-gap lists are predefined for seven domains; other domains use a general software-developer list.
App.py is a large single file (about 5,000 lines).
🩺 Troubleshooting
Problem	Fix
Error loading spaCy model 'en_core_web_sm'	Run python -m spacy download en_core_web_sm
Warning that the model was trained on another scikit-learn version	Usually harmless. If predictions look wrong, retrain with python soft_skill_role_trainer.py
Chatbot says it is not configured or is limited	Set GEMINI_API_KEY in .env (or Streamlit secrets) and restart
"Running without persistence"	No database is configured. Set DATABASE_URL, or the DB_* variables for MySQL
Admin portal is inaccessible	Set ADMIN_PASSWORD and restart
"No text could be extracted from the PDF"	The PDF is probably image-only. Use a text-searchable PDF, or set a Gemini key so OCR can run
No internships showing	A source may be unavailable or blocked. Check your connection and set JOOBLE_API_KEY for Jooble results
🗺 Roadmap

Near-term

[ ] Resume version history and score comparison across uploads
[ ] DOCX support
[ ] Split App.py into modules and pages
[ ] Wire the GitHub and RemoteOK scrapers into the job flow

Medium-term

[ ] More job sources (LinkedIn, Indeed)
[ ] OAuth-based admin authentication
[ ] Docker image for self-hosting
[ ] Larger training dataset with more tech-focused roles

Long-term

[ ] Interview question generation based on role and skill gaps
[ ] Multi-language resume support
🤝 Contributing

Contributions are welcome. Fork the repository, then:

bash
git clone https://github.com/<your-username>/InternHunt.git
cd InternHunt
git checkout -b feature/your-change
# make your changes
git commit -m "Add: brief description"
git push origin feature/your-change

Then open a pull request.

Good places to start

Area	Where
New job source	Follow the pattern in job_scrapers.py or api_services.py
Model improvements	soft_skill_role_trainer.py and the notebook
Skill vocabulary	_get_valid_skills() in resume_parser.py
ATS logic	AnalyticsUtils in utils.py
UI	styles.py
🔒 Privacy

Uploaded resumes are processed to produce your analysis, and when a database is configured, the parsed profile (name, email, score, skills) is stored for the admin dashboard. Resume text and chat messages are sent to Google Gemini when the AI features are enabled. Read the full Privacy Policy before uploading a personal resume to a hosted instance.

📄 License and Credits

Released under the MIT License. See LICENSE for the full text, including the original copyright notice.

This project builds on an earlier open-source resume analyzer by Shubham Sharma, extended by Sujal Singhal with the ATS engine, ML pipeline, Gemini mentor, job aggregation, and redesigned UI.
Google Gemini, Streamlit, scikit-learn, spaCy, and Neon
Remotive and Jooble for job data APIs
👨‍💻 About the Developer

Sujal Singhal, B.Tech Computer Science student interested in Data Science and AI.

InternHunt started as a way to understand what ATS systems evaluate, and whether an ML pipeline could give students specific, useful resume feedback instead of generic tips. It grew into a full application covering NLP, classification, a custom scoring engine, multi-source job aggregation, database persistence, and a Gemini-powered assistant.

GitHub LinkedIn Portfolio Email

<div align="center">

If this project helped you, consider giving it a ⭐

🚀 Open the Live App

</div>
