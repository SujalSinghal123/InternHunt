<div align="center"> <img src="./screenshots/banner.png" alt="InternHunt banner" width="100%"/>
🎯 InternHunt
Know exactly why your resume gets rejected, and what to fix.

Upload a PDF resume and get an explainable ATS score, a predicted career domain, missing skills, course suggestions, live internships, and a resume-aware AI mentor, all in one app.

<br/>

<a href="https://sujal-internhunt.streamlit.app/"><img src="https://img.shields.io/badge/%F0%9F%9A%80%20Try%20the%20Live%20Demo-sujal--internhunt.streamlit.app-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Live demo"/></a>

<br/>

Python Streamlit scikit-learn spaCy Gemini PostgreSQL Show Image

Show Image Show Image Show Image Show Image Show Image

🚀 Live App  ·  💻 GitHub  ·  🌐 Portfolio  ·  📘 Project Report

<br/> <p> <a href="#-features">✨ Features</a> &nbsp;|&nbsp; <a href="#-application-walkthrough">🖼 Screenshots</a> &nbsp;|&nbsp; <a href="#-quick-start">🚀 Quick Start</a> &nbsp;|&nbsp; <a href="#-machine-learning-pipeline">🧠 ML</a> &nbsp;|&nbsp; <a href="#-ats-scoring-model">📊 ATS</a> &nbsp;|&nbsp; <a href="#-faq">❓ FAQ</a> </p> </div>
📑 Table of Contents
Overview
Why InternHunt
Try It in 60 Seconds
Features
Application Walkthrough
How It Works
Architecture
Design Decisions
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
Testing
Known Limitations
FAQ
Troubleshooting
Roadmap
Contributing
Privacy
Documentation
License and Credits
Citation
Team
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
Codebase	13 Python modules, about 11,600 lines
Feature highlights
📄 Parse	📊 Score	🧠 Predict
Text, contacts and skills from any PDF, with OCR fallback for scans	100-point explainable ATS score with strong and weak areas	Top-3 career domains with High / Medium / Low confidence
🎯 Close the gap	💼 Apply	🤖 Ask
Missing skills and curated courses for your domain	Live internships from 3 sources, filtered to your profile	A Gemini mentor that has read your resume
🌟 Why InternHunt
Typical resume checker	InternHunt
One number, logic hidden	5 factors + 3 penalties, every point explained
Stops at the score	Continues to skill gap, courses, internships, mentor
Fails on scanned PDFs	Gemini OCR fallback for image-only files
Generic advice	Mentor chat that has read your resume
Needs paid plans	Runs on free tiers; database and AI are optional
Breaks if one service is down	Per-source error handling, the page keeps working
⚡ Try It in 60 Seconds
Open the live app. If it has been idle, give it a few seconds to wake up.
Upload any text-based PDF resume.
Read your ATS score and the strong and weak areas.
Check the top-3 predicted domains and the skills you are missing.
Browse matching internships, then ask the AI mentor what to improve first.

[!TIP] Don't want to upload a personal resume to a public demo? Run it locally with the Quick Start. The database is optional, so nothing has to be stored.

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
A user level (Beginner / Intermediate / Advanced) derived from the score and skill count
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
<details> <summary><b>Sequence of a full analysis</b></summary>
Database
Job APIs
Gemini
ML model
Parser / ATS engine
Streamlit UI (App.py)
Database
Job APIs
Gemini
ML model
Parser / ATS engine
Streamlit UI (App.py)
User
Upload PDF
Read text, parse contacts and skills
OCR fallback (only if under 50 words)
Predict top-3 domains
Domains + confidence
Compute ATS score
Score, strengths, suggestions
Fetch jobs in parallel
Filtered listings
Insert analysis record
Show dashboard
Ask the mentor
Prompt + resume context
Streamed reply
User
</details>
🏗 Architecture
🗄 Data and integrations
database.py
api_services.py
job_scrapers.py
Gemini API
🧠 Intelligence
TF-IDF + MLP
spaCy + fuzzy
chat_service.py Gemini
Skill-gap engine
⚙️ Application
resume_parser.py
utils.py ATS engine
Courses.py
config.py / error_handler.py
🖥 Presentation
Landing + upload
Analysis dashboard
AI mentor sidebar
Admin portal
Layer	Responsibility
Presentation	Landing page, upload, dashboards, chat sidebar, admin portal
Application	Parsing, ATS scoring, course catalog, configuration, error handling
Intelligence	Career classification, skill matching, Gemini mentor and OCR
Data and integrations	PostgreSQL/MySQL, Jooble, Remotive, Internshala
🧭 Design Decisions
Decision	Why
Streamlit for the whole app	One language (Python) for UI, ML and glue code. Fast to build and free to host.
Heuristic ATS score, not a black box	Students need to know why. Every point maps to a documented rule.
TF-IDF + MLP	Lightweight, runs on CPU in milliseconds, and works on a small dataset without a GPU.
Fuzzy labels beside probabilities	"Medium" is easier to act on than "0.62", and it shows uncertainty honestly.
Gemini OCR only as a fallback	Keeps the common path free and fast. AI is used only when plain extraction fails.
Parallel job fetching	Three sources in the time of one. A failing source is skipped, not fatal.
Optional database and AI	The app works with an empty .env, so anyone can try it without accounts.
Session state for reruns	Streamlit reruns on every click. Resume IDs prevent re-parsing and duplicate rows.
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

[!NOTE] Minimum setup: the app starts even with an empty .env. Without a Gemini key the chatbot and OCR are limited, without a database nothing is saved, and without ADMIN_PASSWORD the admin portal stays locked. NLTK data downloads automatically on first run.

[!WARNING] The first install is large because requirements.txt pulls in several heavy libraries. Use a fresh virtual environment.

What works without any keys?
Feature	No keys	With keys
PDF parsing and skill extraction	✅	✅
ATS score and suggestions	✅	✅
Career prediction and skill gap	✅	✅
Course recommendations	✅	✅
Remotive and Internshala jobs	✅	✅
Jooble jobs	❌	✅ JOOBLE_API_KEY
AI mentor, suggestions, OCR fallback	❌	✅ GEMINI_API_KEY
Saving analyses	❌	✅ DATABASE_URL
Admin portal	❌	✅ ADMIN_PASSWORD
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

[!IMPORTANT] With only 166 samples the metrics are indicative, not production-grade. See Known Limitations.

📊 ATS Scoring Model

The score is a transparent heuristic, not a reverse-engineered commercial ATS, so every point can be explained to the candidate.

Factor	Max points	What is checked
Content quality	50	Contact info, summary, education, projects, achievements
Keyword relevance (including role alignment)	20	Skill coverage and fit with the target role
Formatting	15	Section headers, structure, bullets, length
Experience impact	10	Recency of dates and quantified results
Readability	5	Sentence length and reading ease
50%
20%
15%
10%
5%
ATS score weights (100 points)
Content quality
Keyword relevance
Formatting
Experience impact
Readability

Penalties are subtracted from the sum:

Condition	Penalty
No Experience section	−25 (−10 if the resume looks like a student's, with Education or Projects)
No Skills section	−15
No Summary / Objective	−5

Scanned-PDF cap: with under 100 words, the total is capped at 40 and the user is advised to upload a text-searchable PDF.

User level: Advanced (score ≥ 80 and ≥ 10 skills), Intermediate (score ≥ 60 and ≥ 5 skills), otherwise Beginner.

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

user_data
serial
ID
PK
varchar
Name
varchar
Email_ID
varchar
resume_score
varchar
Timestamp
varchar
Page_no
text
Predicted_Field
text
User_level
text
Actual_skills
text
Recommended_skills
text
Recommended_courses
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

[!CAUTION] Never commit .env or real API keys. Only .env.example belongs in the repository.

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
    ├── docs/                   # Project report (PDF)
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
🧪 Testing

Behaviour was checked manually against this scenario list. Use it as a regression checklist after changes.

#	Scenario	Expected result
1	Upload a text-based PDF	Text, contacts and skills are extracted
2	Upload a scanned PDF with a Gemini key	OCR fallback runs and recovers the text
3	Upload a scanned PDF without a Gemini key	A clear message asks for a text-searchable PDF
4	Resume with no Experience section	Penalty applied and listed as a weak area
5	Resume under 100 words	Score capped at 40 with advice
6	Any valid resume	Top-3 domains with confidence labels
7	One job source unavailable	The other sources still show results
8	No database configured	App runs and skips saving
9	ADMIN_PASSWORD not set	Admin portal stays locked with setup help
10	Same file re-run by Streamlit	No second parse and no duplicate database row

Model quality is measured separately (see Evaluation).

⚠️ Known Limitations
The classifier is trained on 166 samples. Metrics are indicative, and the confidence labels exist to make uncertainty visible.
Some classes come from the public dataset (for example Advocate, Arts, Sales), so the model isn't limited to tech roles.
The ATS score is a heuristic and may differ from any specific employer's system.
Scrapers depend on third-party page layouts and may need updates when those change.
Only PDF uploads are supported.
Skill-gap lists are predefined for seven domains; other domains use a general software-developer list.
App.py is a large single file (about 5,000 lines).
❓ FAQ
<details> <summary><b>Is the ATS score the same as a real company's ATS?</b></summary>

No. It is an open heuristic that checks the things most parsers care about: clear sections, real text, relevant keywords, quantified results, and readability. Different employers use different systems, so treat the score as guidance.

</details> <details> <summary><b>Do I need API keys to try it?</b></summary>

No. Parsing, scoring, career prediction, courses, and Remotive/Internshala jobs work with an empty .env. Keys only unlock Gemini features, Jooble jobs, saving, and the admin portal. See the table.

</details> <details> <summary><b>Why is the prediction labelled "Low" or "Medium" sometimes?</b></summary>

The model was trained on a small dataset, so it shows its uncertainty instead of hiding it. A Medium or Low label usually means your resume overlaps several domains. Check the top-3 list.

</details> <details> <summary><b>My PDF is a scan. Will it work?</b></summary>

Yes, if GEMINI_API_KEY is set. When fewer than 50 words are extracted, the file is sent to Gemini for OCR. Without a key, upload a text-searchable PDF.

</details> <details> <summary><b>Is my resume stored?</b></summary>

Only if a database is configured, and then only the parsed profile (name, email, score, skills and related fields). When AI features are on, resume text and chat messages are sent to Google Gemini. See PRIVACY.md.

</details> <details> <summary><b>Can I retrain the model with my own data?</b></summary>

Yes. Put UpdatedResumeDataSet.csv (or a CSV with the same columns) in the project root and run python soft_skill_role_trainer.py.

</details>
🩺 Troubleshooting
Problem	Fix
Error loading spaCy model 'en_core_web_sm'	Run python -m spacy download en_core_web_sm
Warning that the model was trained on another scikit-learn version	Usually harmless. If predictions look wrong, retrain with python soft_skill_role_trainer.py
Chatbot says it is not configured or is limited	Set GEMINI_API_KEY in .env (or Streamlit secrets) and restart
"Running without persistence"	No database is configured. Set DATABASE_URL, or the DB_* variables for MySQL
Admin portal is inaccessible	Set ADMIN_PASSWORD and restart
"No text could be extracted from the PDF"	The PDF is probably image-only. Use a text-searchable PDF, or set a Gemini key so OCR can run
No internships showing	A source may be unavailable or blocked. Check your connection and set JOOBLE_API_KEY for Jooble results
Install takes very long	The first install pulls heavy libraries. Use a fresh virtual environment and a stable connection
🗺 Roadmap

Near-term

[ ] Resume version history and score comparison across uploads
[ ] DOCX support
[ ] Split App.py into modules and pages
[ ] Wire the GitHub and RemoteOK scrapers into the job flow
[ ] Match a resume against a pasted job description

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

📘 Documentation
Document	Description
Project Report (PDF)	Full B.Tech report: design, implementation, results, appendices
PRIVACY.md	How resume data, chat messages and stored profiles are handled
LICENSE	MIT License with the original copyright notice
.env.example	Every environment variable the app reads
📄 License and Credits

Released under the MIT License. See LICENSE for the full text, including the original copyright notice.

This project builds on an earlier open-source resume analyzer by Shubham Sharma, extended by Sujal Singhal with the ATS engine, ML pipeline, Gemini mentor, job aggregation, and redesigned UI.
Google Gemini, Streamlit, scikit-learn, spaCy, and Neon
Remotive and Jooble for job data APIs
📎 Citation

If you use InternHunt in academic work, you can cite it as:

bibtex
@software{internhunt2026,
  title  = {InternHunt: An AI-Powered Resume Intelligence and Internship Recommendation Platform},
  author = {Singhal, Sujal and Singh, Vaibhav and Kant, Akshay},
  year   = {2026},
  url    = {https://github.com/SujalSinghal123/InternHunt}
}
👥 Team

InternHunt is a B.Tech (Computer Science and Engineering) project at Dr. Ambedkar Institute of Technology for Divyangjan, Kanpur, session 2026-27.

Name	Roll No.
Sujal Singhal	63
Vaibhav Singh	70
Akshay Kant	03
About the lead developer

Sujal Singhal, B.Tech Computer Science student interested in Data Science and AI.

InternHunt started as a way to understand what ATS systems evaluate, and whether an ML pipeline could give students specific, useful resume feedback instead of generic tips. It grew into a full application covering NLP, classification, a custom scoring engine, multi-source job aggregation, database persistence, and a Gemini-powered assistant.

GitHub LinkedIn Portfolio Email

<div align="center">

If this project helped you, consider giving it a ⭐

🚀 Open the Live App

</div>
