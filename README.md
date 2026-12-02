# 🛡️ CyberShield

### Cybersecurity Awareness & Threat Analysis Platform

**Protect Your Digital World. Stay One Step Ahead.**

![CyberShield Application Preview](image.png)

CyberShield is a student-developed cybersecurity platform designed to help users understand digital threats, recognize suspicious messages, inspect URLs and develop safer online habits.

It combines an interactive React frontend with a Python FastAPI backend and an explainable, rule-based message analysis system.

<p align="center">
  <a href="https://cybershield-web-three.vercel.app/">Live Website</a> ·
  <a href="https://cybershield-api-brown.vercel.app/docs">API Documentation</a>
</p>

---

## 🌐 Live Deployment

| Component | Deployment |
|---|---|
| CyberShield Web Application | [Open Website](https://cybershield-web-three.vercel.app/) |
| Python FastAPI Backend | [API Documentation](https://cybershield-api-brown.vercel.app/docs) |
| API Health Check | [Check API Status](https://cybershield-api-brown.vercel.app/api/v1/health) |

The source-code repository is intentionally private. This repository serves as the public project showcase.

## ✨ Features

### Message Analyzer
- Rule-based analysis of potentially suspicious messages.
- Risk scoring and risk classification.
- Detection indicators and supporting evidence.
- Explanations and practical safety recommendations.
- Local analysis and optional Python backend analysis.

### URL Inspector
- Educational URL inspection.
- Identification of potentially suspicious URL characteristics.
- Guidance for safer browsing.

### Threat Intelligence Library
- Educational information about common cybersecurity threats.
- Threat categories and prevention advice.

### Security Lab
- Interactive cybersecurity learning challenges.
- Practical security awareness exercises.

### Academy and Quiz
- Structured cybersecurity lessons.
- Interactive knowledge checks.
- Saved quiz performance and learning progress.

### Dashboard and Profile
- Learning activity and progress information.
- XP and achievements.
- Profile customization.
- Saved application preferences.

## 🧰 Technology Stack

**Frontend**
- React
- JavaScript
- Vite
- CSS

**Backend**
- Python
- FastAPI
- Pydantic
- Uvicorn

**Development and Deployment**
- Git and GitHub
- GitHub Desktop
- Vercel
- Automated frontend and backend testing

## 🏗️ Architecture

CyberShield uses a separated frontend and backend architecture.

```text
                         USER
                           |
                           v
                  React + Vite Frontend
                           |
                 +---------+---------+
                 |                   |
                 v                   v
           Local Analysis       Python API
                                     |
                                     v
                              FastAPI Backend
                                     |
                                     v
                             Rule-Based Analyzer
                                     |
                                     v
                               JSON Response
                                     |
                                     v
                              React Interface
```

The frontend communicates with the Python backend through HTTP API requests.

The backend exposes endpoints for health checks and message analysis.

## 🔬 Detection Research

CyberShield includes a separate experimental research process investigating the performance and limitations of rule-based suspicious-message detection.

Research stages included:

- Baseline establishment.
- Candidate V1 development.
- Candidate V2 development.
- Candidate V3 development.
- Development dataset evaluation.
- Independent synthetic holdout evaluation.
- Reproducibility and integrity verification.

### Independent Evaluation — Phase 5E

The final independent synthetic holdout contained 300 examples:

- 120 benign messages.
- 120 suspicious messages.
- 60 ambiguous messages.

Ambiguous examples were excluded from the binary classification metrics.

| Implementation | Accuracy | Precision | Recall | F1 |
|---|---:|---:|---:|---:|
| Frozen baseline | 50.00% | 0.00% | 0.00% | 0.00% |
| Candidate V1 | 51.25% | 100.00% | 2.50% | 4.88% |
| Candidate V2 | 52.50% | 80.00% | 6.67% | 12.31% |
| Candidate V3 | 50.83% | 100.00% | 1.67% | 3.28% |

**Research conclusion:** Candidate V2 achieved the strongest F1 score on this independent synthetic holdout, but all candidates demonstrated poor generalization.

None of the experimental candidates was promoted to production.

These synthetic measurements do not establish real-world phishing detection performance.

## 🧪 Testing and Reliability

The recorded Phase 5 verification included:

- Frontend automated tests.
- Python backend tests.
- FastAPI endpoint testing.
- API integration checks.
- URL Inspector tests.
- Storage-related tests.
- Linting.
- Production build verification.
- Research artifact integrity checks.

Latest recorded verification:
- Frontend tests: 14 passed.
- Backend tests: 15 passed.
- Oxlint: Passed.
- Vite production build: Passed.

Browser automation, screen-reader testing and dependency vulnerability scanning remain areas for further verification.

## 🔒 Privacy and Limitations

CyberShield is designed with a local-first approach.

- Local analysis is available independently of the remote backend.
- Python analysis requires the user's explicit selection and consent.
- Submitted messages used for Python analysis are sent to the backend for processing.
- The application is not intended to collect passwords, OTPs or private credentials.
- Detection uses explainable rules, not an external AI service.
- Risk scores are not scientifically validated probabilities.
- Suspicious indicators are not definitive proof of phishing.

Only fictional examples should be used when demonstrating the application.

## 🎯 Project Goals

CyberShield was developed to combine practical cybersecurity awareness, explainable detection, educational tools and reproducible technical research in one application.

The project demonstrates work across frontend development, backend API engineering, cybersecurity education, rule-based detection, testing and deployment.

---

**Project:** CyberShield  
**Live Website:** https://cybershield-web-three.vercel.app/  
**API Documentation:** https://cybershield-api-brown.vercel.app/docs  
**Showcase Repository:** https://github.com/latorkingyt/cybershield-portfolio
