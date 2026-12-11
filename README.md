# AI Resume Analyzer

An intelligent resume analysis system that uses Natural Language Processing (NLP) to evaluate resumes, identify skills, predict suitable career roles, and provide personalized recommendations.

## Features

- Automated resume parsing
- Skill and keyword extraction
- Career role prediction
- Personalized skill recommendations
- Course and certification recommendations
- Resume scoring and improvement suggestions
- Interview preparation recommendations
- Admin dashboard and data analytics
- User feedback and rating system
- CSV data export

## Technology Stack

- Frontend: Streamlit, HTML, CSS, JavaScript
- Backend: Python
- Database: MySQL
- NLP: spaCy, NLTK, PyResParser
- Data Analytics: Pandas, Plotly

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/Ananya-1609/AI-Resume-Analyzerr.git
cd AI-Resume-Analyzerr
```

### 2. Create a virtual environment

```bash
python -m venv venvapp
venvapp\Scripts\activate
```

### 3. Install dependencies

```bash
cd App
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

### 4. Configure MySQL

Create a database named cv and configure the database credentials securely in App.py.

### 5. Run the application

```bash
streamlit run App.py
```

## Project Objectives

- Help students improve their resumes.
- Identify relevant skills and career opportunities.
- Support placement preparation.
- Provide resume insights through data analytics.

## Screenshots

### Resume Analysis

![Resume Analysis](screenshots/user/2-analysis.jpg)

### Skill Recommendations

![Recommendations](screenshots/user/3-recom.png)

### Admin Dashboard

![Dashboard](screenshots/admin/2-user-data.png)

## Future Enhancements

- ATS compatibility analysis
- AI-powered resume suggestions
- Job description matching
- Interview question generation
- Advanced career recommendations

## Repository Maintainer

Suguri Sai Ananya

GitHub: https://github.com/Ananya-1609

## Credits

Adapted from an open-source AI Resume Analyzer project.
Original copyright and attribution are retained in LICENSE.

## License

See the LICENSE file for details.
