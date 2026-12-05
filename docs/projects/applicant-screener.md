---
hide:
  - toc
---

# Geospatial Applicant Screener

*Screen hundreds of applications for any geospatial role against the job's own requirements — with evidence for every score.*

![Geospatial Applicant Screener landing page](../assets/images/applicant-screener.png)

[:material-open-in-new: Live app](https://geospatial-applicant-screener.streamlit.app/){ .md-button .md-button--primary }
[:fontawesome-brands-github: Source code](https://github.com/SujanParajuli-GISP/geospatial-applicant-screener){ .md-button }

`Python` `Streamlit` `NLP` `Claude API` `Flask` `Docker` `pytest`

## Overview

Hiring for GIS and remote sensing roles means reading stacks of resumes full of specialised
terms — ArcGIS, PostGIS, lidar, SAR, Earth Engine, hydrologic modelling. This tool screens
applications for **any geospatial role** (GIS analyst, remote sensing, geospatial data science,
web GIS development, cartography, survey/UAV/lidar, utilities, hydrology, emergency management,
GEOINT, marine, energy, research and management) and explains every score.

> It ranks and explains; **a human makes every hiring decision.**

## Key features

- **Define the job three ways** — pick one of **18 role presets**, paste a job description or
  Statement of Work and let the screener derive the criteria, or choose skill areas yourself.
  From a posting it detects which of **25 geospatial skill areas** matter, weights them, and
  proposes must-have checks and keywords.
- **Upload a resume, see the decision** — *Moves forward / Needs human review / Does not move
  forward*, with the score, the reasoning, the arithmetic, every rule and point, and the quoted
  sentences behind them.
- **Rank hundreds at once** — upload a folder or ZIP of mixed resumes and cover letters with any
  file names; files are grouped into applicants by content, ranked, and exported to an Excel
  workbook with a review list.
- **Reads almost anything** — PDF, DOCX, DOC, TXT, RTF, HTML, ODT, XLSX, PPTX, ZIP, and scanned
  documents or photos through OCR.
- **Three scoring engines** — *rules* (offline, free, deterministic), *LLM* (Claude), and
  *hybrid*.

## Privacy and safety by design

- Names and contact details are **redacted before any API call**, and a `--blind` mode hides
  names from reviewers.
- Claude modes need both an API key and an explicit consent tick; only redacted text is sent.
- Text inside applications is treated as data, never as instructions — the pipeline resists and
  flags prompt-injection attempts.
- The hosted app is password-protected and stateless: nothing is stored server-side.

## Architecture

| Component | Role |
|-----------|------|
| `geospatial_screener/` | Core pipeline: discover → extract → classify → group → score → report, plus the job-description profiler, LLM client and redaction |
| `config/skill_library.yaml` | 25 skill areas (terms and points), must-have checks and interview questions |
| `config/profiles/` | 18 role presets, each a weighted set of skill areas and checks |
| `streamlit_app.py`, `streamlit_ui/` | Hosted web app: dashboard, pipeline (kanban) board, applicant detail, criteria editor |
| `webapp/` | Optional local Flask interface with saved history |
| CLI | `python -m geospatial_screener run --input ... --profile remote_sensing_analyst` |
| `tests/` | pytest suite that runs fully offline, no API key needed |

The project was built spec-first, with requirements, design, task and deployment documents, and
ships with a Dockerfile for Render, Railway, Fly.io, Google Cloud Run or Azure. Every example
applicant in the repository is **synthetic**.
