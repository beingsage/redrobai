# Redrob AI Campus Hackathon: Resume Matching Engine

A Python-based resume matching engine that uses TF-IDF vectorization and cosine similarity to rank candidates against job descriptions.

## Overview

This project implements an intelligent resume-to-job matching system for the Redrob AI Campus Hackathon. It normalizes noisy resume skills, builds semantic vectors, and ranks top 3 candidates for each job opening.

## Architecture

![Architecture Diagram](excallidraw.png)

*Excalidraw diagram showing the complete pipeline flow from skill normalization through ranking.*

## Features

- **Skill Normalization**: Handles typos and variations (e.g., "Pyhton" → "python", "Reacts" → "react")
- **Deduplication**: Removes duplicate skills per resume
- **TF-IDF Vectorization**: Computes term frequency-inverse document frequency scores manually
- **Cosine Similarity**: Ranks candidates using vector similarity
- **Multi-criteria Scoring**: Considers required vs. preferred skills
- **Validation**: Built-in assertion checks for data integrity

## Sample Output

![Output Results](output.png)

*Shows the top 3 ranked candidates for each job description with similarity scores.*

## Key Components

### Data Pipeline
1. **Normalization** - Raw skills → Canonical skills via alias map
2. **Vocabulary Building** - Shared vocabulary from all 10 resumes
3. **TF-IDF Computation** - Build document vectors for resumes
4. **JD Vectorization** - Binary vectors for job descriptions
5. **Ranking** - Cosine similarity scoring and sorting

### Input Data
- **10 Resumes** - Diverse skill sets from interns and developers
- **3 Job Descriptions** - Kakao (ML Engineer), Naver (Backend), Line (Frontend)
- **Skill Aliases** - 90+ skill variations normalized to canonical forms

## Formula Reference

```
TF(skill, resume) = 1 / unique_skills_count (after deduplication)
IDF(skill) = ln(10 / document_frequency)
TF-IDF = TF × IDF
Cosine(A, B) = (A · B) / (|A| × |B|)
```

## Usage

Run all cells in the Jupyter notebook:

```bash
jupyter notebook redrob_resume_matching_engine.ipynb
```

## Submission Format

Results are formatted as:
```
JD-1 — Kakao (ML Engineer)
Candidate1(score), Candidate2(score), Candidate3(score)

JD-2 — Naver (Backend Engineer)
Candidate1(score), Candidate2(score), Candidate3(score)

JD-3 — Line (Frontend Engineer)
Candidate1(score), Candidate2(score), Candidate3(score)
```

## Implementation Details

- **Python Standard Library Only** - No external ML libraries required
- **Manual Vector Math** - Dot product, Euclidean norm, and cosine similarity computed from scratch
- **Exact Algorithm** - Implements problem constraints precisely
- **Alphabetical Tie-Breaking** - Deterministic ranking when scores match

## Files

- `redrob_resume_matching_engine.ipynb` - Main implementation
- `excallidraw.png` - System architecture diagram
- `output.png` - Sample execution output
- `README.md` - This file

---

Built for the Redrob AI Campus Hackathon | Python 3
