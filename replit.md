# ATS Resume Analyzer

## Overview
A web application that analyzes resumes for ATS (Applicant Tracking System) compatibility, provides scoring, and offers AI-powered improvement suggestions based on job descriptions.

## Recent Changes
- **2025-10-27**: Initial project setup
  - Created FastAPI backend for resume processing
  - Set up React frontend with Vite
  - Integrated OpenAI API for resume analysis

## Project Architecture

### Tech Stack
- **Frontend**: React with Vite, Tailwind CSS
- **Backend**: FastAPI (Python 3.11)
- **AI/ML**: OpenAI API for NLP tasks
- **File Processing**: PyPDF2, python-docx

### Directory Structure
```
/backend           # FastAPI application
  /app
    main.py       # API endpoints
    utils.py      # Resume parsing utilities
  requirements.txt
/frontend         # React SPA
  /src
    /components   # React components
    App.jsx      # Main application
  package.json
```

### Key Features (MVP)
1. Resume file upload (PDF, DOCX)
2. Job description input
3. AI-powered resume parsing
4. ATS compatibility scoring (0-100)
5. Keyword matching analysis
6. Improvement suggestions
7. Visual score dashboard

## User Preferences
- None specified yet

## Next Phase Features
- User accounts and authentication
- MongoDB integration for persistent storage
- Resume history tracking
- Resume template library
- Bulk analysis for recruiters
