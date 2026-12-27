SkillSwap Connect

A full-stack skill-exchange platform where users offer the skills they have, request the skills they need, and get matched through intelligent, fairness-aware recommendations.

Features
List skills you can offer and skills you want to learn
Semantic skill matching using TF-IDF vectorization and cosine similarity
Effort and fairness scoring for balanced skill-swap suggestions
Matching API that serves real-time suggestions to the frontend
How Matching Works
Users’ offered and needed skills are converted into TF-IDF vectors.
Cosine similarity measures how closely one user’s offer matches another’s need.
Effort and fairness scoring helps keep suggested swaps balanced.
The matching API returns the suggestions to the frontend.
Tech Stack
Area	Tools
Language	Python
Backend	Django, Django REST Framework
Matching / NLP	Scikit-learn, TF-IDF, spaCy, NumPy, Pandas
Database	PostgreSQL
Getting Started

Prerequisites: Python 3, PostgreSQL and Git.

bash
git clone <repository-url>
cd <project-folder>
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt

Set your PostgreSQL credentials in the project settings or environment file, then run:

bash
python manage.py migrate
python manage.py runserver

The app runs at http://127.0.0.1:8000/.

My Contribution (Agrima Srivastava)

AI and matching logic: designed the skill-matching algorithm, built the effort and fairness scoring, and integrated a dedicated matching API with the Django REST Framework backend.
