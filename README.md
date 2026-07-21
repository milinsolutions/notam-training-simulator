# NOTAM Training Simulator

**Desktop-based NOTAM classification training tool with automated analyst performance reporting**

---

## Overview
NOTAM Training Simulator is a standalone desktop application that delivers structured, data-driven NOTAM classification practice to new analysts — automatically tracking responses and delivering formatted performance reports to trainers without manual effort. Built as a self-contained executable requiring no Python installation, it runs on any shared workstation and integrates directly into the analyst onboarding workflow.

---

## Executive Summary
Developed to address a documented gap in analyst onboarding: new analysts required 3–5 months to reach full proficiency, and trainers had no structured way to measure baseline classification ability or track improvement objectively. The simulator replaces informal, manually curated training examples with a consistent, data-driven assessment experience — and eliminates the manual effort of collecting and compiling trainee feedback through automated session reporting.

---

## The Problem
Every analyst departure and replacement introduces a proficiency gap that elevates team error rates for months. Internal quality data confirmed a 4x increase in error rate per 1,000 NOTAMs over a two-year period — directly correlated with consecutive analyst departures and overlapping onboarding periods.

The training process had several structural weaknesses:

- **No standardised practice material** — trainers manually selected examples on an ad-hoc basis
- **No baseline measurement** — no objective way to assess where a new analyst started or how quickly they improved
- **Manual feedback collection** — trainers had to ask trainees for results and compile responses manually
- **No performance data** — nothing captured to identify which NOTAM types or patterns caused the most errors
- **Inconsistent experience** — training quality varied depending on trainer availability and example selection

---

## The Solution
A desktop training simulator that presents analysts with real NOTAM examples from a labelled operational dataset, records their classification decisions in real time, and automatically emails a structured Excel performance report to the trainer at session end — with zero manual effort required from either party after the session begins.

---

## Architecture

**Component overview:**

```
Labelled NOTAM Dataset (1,500 examples)
            │
            ▼
Training Simulator (.exe)
            │
     ┌──────┴──────┐
     ▼             ▼
Analyst UI    Session Logger
(CustomTkinter)   (CSV)
                  │
                  ▼
          Excel Report Generator
                  │
                  ▼
        Automated Email Delivery
                  │
                  ▼
            Trainer Inbox
```

**Security architecture:**
SMTP credentials are protected using Fernet symmetric encryption. The encryption key is embedded within the compiled application. Credentials are decrypted only in memory immediately before SMTP authentication and are never persisted in plaintext. The compiled binary is further protected using PyArmour to increase resistance against reverse engineering of application logic and embedded assets.

**Deployment:**
Compiled to a self-contained .exe using PyInstaller with sys._MEIPASS resource path resolution for bundled assets. No Python installation required on trainee machines. Deployable via simple file share.

---

## Features

- **1,500 labelled NOTAM examples** — drawn from real operational data covering rule-required and not-required classifications
- **Non-repeating randomised sessions** — each NOTAM is presented only once per training session using a draw-deck algorithm
- **Real-time session logging** — every classification decision recorded with timestamp as the session progresses
- **Automated Excel report generation** — structured performance report compiled at session end
- **Automated email delivery** — report sent directly to trainer inbox without manual intervention
- **Fernet credential encryption** — SMTP credentials encrypted at rest, decrypted in memory only at send time
- **PyArmour obfuscation** — compiled binary protected against reverse engineering
- **Zero installation** — self-contained .exe runs on any Windows workstation without Python
- **Modern UI** — CustomTkinter interface providing a clean, accessible experience for trainees
- **No network dependency during session** — runs fully offline, only requires connectivity at report send

---

## Technical Stack

- **UI Framework:** CustomTkinter
- **Encryption:** cryptography (Fernet)
- **Email Delivery:** smtplib, EmailMessage
- **Reporting:** Native SpreadsheetXML (.xls) generation
- **Compilation:** PyInstaller with sys._MEIPASS asset bundling
- **Obfuscation:** PyArmour
- **Configuration:** python-dotenv

---

## AI-Assisted Development

This project was developed using AI-assisted engineering practices to accelerate implementation, documentation, debugging, and iterative refinement.

AI served as an engineering accelerator throughout development, while architectural decisions, workflow design, operational validation, testing, and final implementation decisions remained under human review and responsibility.

This reflects my approach to modern engineering: combining domain expertise with AI to rapidly deliver practical, reliable operational solutions.

---

## Business Impact

| Metric | Before | After |
|---|---|---|
| Training material | Ad-hoc manual selection | 1,500 labelled operational examples |
| Baseline measurement | None | Objective per-session scoring |
| Feedback collection | Manual trainer request | Automated Excel report to inbox |
| Performance tracking | None | Session-by-session data capture |
| Trainer preparation time | Significant | Zero post-setup |
| Deployment | N/A | Single .exe file share |
| Consistency | Variable | Identical experience every session |

**Direct connection to quality data:** Internal QA analysis confirmed a 4x increase in error rate per 1,000 NOTAMs over two years, directly linked to analyst turnover and onboarding gaps. The simulator addresses the root cause by standardising and measuring the proficiency development process.

---

## Operational Validation

Reviewed and validated by the team trainer prior to deployment. The trainer confirmed the simulator addressed a genuine gap in the onboarding process, reduced manual assessment effort, and provided consistent, structured trainee evaluation.

---

## Engineering Principles

NOTAM Training Simulator was designed around trainer efficiency and trainee consistency.

Core design principles include:

- Zero friction deployment — single executable, no installation dependencies
- Secure by default — credentials encrypted at rest, never exposed in plaintext
- Automation over manual effort — report generation and delivery require no trainer action post-setup
- Data-driven onboarding — objective session data replaces subjective trainer impression
- Domain-grounded dataset — labelled examples drawn from real operational NOTAMs, not synthetic data
- Human-centred design — UI optimised for trainee focus on classification decisions, not tool operation
- Reuse operational knowledge — leverage existing validated datasets across multiple engineering solutions where appropriate
---

## Current Status

Deployed and in active use within the analyst onboarding workflow. Trainer validated. Dataset of 1,500 labelled NOTAM examples maintained and expandable as new operational data becomes available.

---

## Future Roadmap

Planned enhancements include:

- Web-based version eliminating .exe distribution requirement
- Trainer dashboard for aggregate performance tracking across multiple trainees
- Category-specific training modes targeting high-error NOTAM types
- Spaced repetition algorithm prioritising examples where errors are most frequent
- Integration with quality management reporting for longitudinal proficiency tracking

---

## Lessons Learned

The most valuable outcome of this project was discovering that well-curated operational data becomes a reusable engineering asset. The same labelled NOTAM dataset originally developed to support the NOTAM Command Center's NLP based  NOTAM classification capability later became the foundation of a structured analyst training simulator. This demonstrated that investment in high-quality operational data can create value across multiple independent solutions, enabling both machine-assisted classification and human skill development from the same trusted dataset.

Compiling to a self-contained executable was the right deployment decision for a shared operational environment where IT involvement is a bottleneck. The combination of PyInstaller for bundling and PyArmour for obfuscation added meaningful security to a tool handling sensitive credential material, without adding complexity for the end user.

This project also reinforced that solving internal problems with the same rigour applied to external-facing systems produces better outcomes. A training tool that sends automated performance reports with encrypted credential handling is not over-engineered — it is appropriately engineered for a context where reliability and security matter.

---

*Part of the **[Milin Solutions](https://milinsolutions.com)** portfolio.*