# SkillSwap Connect

A skill-exchange platform where users offer the skills they have, request the skills they need, and get matched through fairness-aware recommendations.

## Features

- List skills you can offer and skills you want to learn
- Semantic skill matching using TF-IDF and cosine similarity
- Effort and fairness scoring for balanced suggestions

## Tech Stack

| Area | Tools |
|---|---|
| Language | Python |
| Backend | FastAPI |
| Matching / NLP | Scikit-learn, TF-IDF, spaCy, NumPy, Pandas |
| Database | PostgreSQL |

## Getting Started

Prerequisites: Git and Docker.

```bash
git clone https://github.com/AGRIMA-SRIVASTAVA13/Skill-Swap.git
cd Skill-Swap
docker compose up --build
```

## My Contribution

Designed the skill-matching algorithm, the effort and fairness scoring, and the matching API.
