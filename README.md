# 🩺 Doctor Connect

**Connected care between Patients, Specialists and Partner Labs, in one platform.**

AI-assisted specialist matching · Fair 7-day consultations · Escrow-protected credits · Verified lab report sync

![Status](https://img.shields.io/badge/status-hackathon%20prototype-0f766e)
![Stack](https://img.shields.io/badge/stack-HTML%20%7C%20CSS%20%7C%20Vanilla%20JS-1d4ed8)
![Dependencies](https://img.shields.io/badge/external%20libraries-0-059669)

---

## 🌟 Overview

Doctor Connect is a connected healthcare ecosystem prototype built for Bangladesh. It brings the three parties of everyday care into one place:

| Patient | Doctor | Partner Lab |
|---|---|---|
| Describes symptoms, finds the right specialist, chats, books appointments | Manages schedule, patients and priority cases, earns from consultations | Pushes verified reports directly to a patient's profile by unique ID |

A patient can go from "I don't feel well" to a matched specialist, a consultation, and a verified lab report in their medical history, without leaving the app.

## ❗ The Problem

- Patients often don't know which specialist to see.
- Online consultations are unfair: payment with no guarantee of a response.
- Lab reports live on paper or scattered PDFs, so doctors rarely see the full history.
- Doctor credentials are hard to trust online, and patients worry about who can read their private data.
- In emergencies, people lose precious time.

## 💡 Our Solution

- **AI symptom triage** routes patients to the correct specialty (it never recommends medicine).
- **Fair 7-day consultation window** with escrow-protected credits. Money is held until the doctor responds and refunded automatically if they don't.
- **Partner Lab sync** pushes verified results straight into the patient's record and their doctor's view.
- **Multi-shot OCR scanner** digitises reports from non-partner labs, with a human verification step.
- **Admin-verified doctors** (BMDC license / certificate review).
- **Strict privacy:** admins can never see private chats or medical/lab reports.

## ✨ Key Features

### Patients (9-tab hub)
1. **Home:** search a doctor, describe symptoms, or open emergency help
2. **Symptoms (AI):** flash cards, free text, or simulated voice input
3. **AI Recommendations:** specialty match and recommended verified doctors
4. **Search Doctors:** dual filter by name and specialty
5. **My Doctors & History:** WhatsApp-style chats, 7-day timers, renewals
6. **Book Appointment:** calendar and time slots with clarifying questions
7. **OCR Lab Reports:** 3-shot scan with human verification, plus Partner Lab reports
8. **Credits & Plans:** wallet, packages, priority subscription, ledger
9. **My Profile:** longitudinal EHR (allergies, labs, medications, vitals)

### Doctors
- Monthly master schedule (standard vs. high-priority slots)
- Active-patient workspace with a Medical Profile Drawer
- Request queue and priority referral queue
- Refer patients to another doctor
- Toggle online consultations ON/OFF
- Convert earned credits to cash

### Partner Labs
- Look up a patient by `PT-XXXX` and push a verified report
- View all reports uploaded by the lab

### Admins
- Approve or reject doctor certificates
- Create Partner Lab accounts (labs cannot self-register)
- Directories and audit logs, with **no access** to chats or medical reports

### Smart Details
- 🚨 Assisted Emergency Safety Check with 999 guidance and nearest Dhaka ER details
- 🕵️ Silent AI priority detection: flags urgent cases for the doctor only
- 🛠️ Developer Offer Manager: change pricing live

## 👥 User Roles

| Role | ID Format | Registration |
|---|---|---|
| Patient | `PT-XXXX` | Instant, self-serve |
| Doctor | `DC-XXXX` | Self-serve, requires Admin certificate verification |
| Partner Lab | `PL-XXXX` | Created by Admin only |
| Admin | n/a | System authority |

## 🏗️ System Architecture

```
┌────────────────────────────────────────────────────────────────┐
│               BROWSER: SINGLE-FILE SPA (HTML/CSS/JS)           │
│                                                                │
│   ┌──────────────────────────────────────────────────────┐     │
│   │        Unified Auth (login / register / routing)     │     │
│   └──────────────────────────┬───────────────────────────┘     │
│                              │                                 │
│   ┌───────────┬──────────────┼─────────────┬───────────┐       │
│   │ PATIENT   │   DOCTOR     │  PARTNER    │  ADMIN    │       │
│   │ PORTAL    │   PORTAL     │  LAB PORTAL │  PORTAL   │       │
│   │ (9 tabs)  │   (4 tabs)   │  (3 tabs)   │  (3 tabs) │       │
│   └─────┬─────┴──────┬───────┴──────┬──────┴─────┬─────┘       │
│         │            │              │            │             │
│   ┌─────▼────────────▼──────────────▼────────────▼─────┐       │
│   │                    CORE ENGINES                    │       │
│   │  • AI Triage Engine   (symptom → specialty)        │       │
│   │  • Consultation Engine (7-day window, renewal)     │       │
│   │  • Credit & Escrow Engine (hold/release/refund)    │       │
│   │  • Appointment Engine (calendar, slots)            │       │
│   │  • OCR Report Module  (multi-shot + human verify)  │       │
│   │  • Lab Sync Engine    (PL-ID → PT-ID record push)  │       │
│   └─────────────────────────┬──────────────────────────┘       │
│                             │                                  │
│   ┌─────────────────────────▼──────────────────────────┐       │
│   │      CENTRAL APP STATE (JSON in localStorage)      │       │
│   └────────────────────────────────────────────────────┘       │
└────────────────────────────────────────────────────────────────┘
```

### Request Flow: Symptom to Report

```
Patient ──symptoms──▶ AI Triage ──▶ Specialty match + verified doctors
                          │
                          └──(if urgent)──▶ Silent priority flag ──▶ Doctor only

Patient ──request 7-day consult──▶ Wallet: credits HELD in escrow
                                        │
                                        ▼
                                  Doctor receives request
                                        │
                    ┌───────────────────┴───────────────────┐
                    ▼                                       ▼
              Doctor ACCEPTS                     Doctor DECLINES / no reply
              7-day chat opens                   Credits auto-REFUNDED
              Credits released to doctor

Partner Lab ──push report via PT-ID──▶ Patient record ──▶ Doctor's Medical Drawer
```

### Consultation & Escrow Lifecycle

```
Requested ─▶ Escrowed ─┬─▶ Active ─┬─▶ Settled (credits released)
                       │           └─▶ Expired ─▶ Renewed ─▶ Active
                       └─▶ Refunded (declined / expired)
```

### Architecture Principles

| Principle | How we apply it |
|---|---|
| Zero dependencies | No frameworks or CDNs; runs offline instantly |
| Strict role isolation | Separate portals per role |
| Privacy by design | Admin views limited to basic profile data |
| Single source of truth | One state object, re-rendered via `renderApp()` |
| Backend-ready | Each engine maps cleanly to a future API service |

## 🛠️ Technology Used

| Layer | Technology |
|---|---|
| Markup | HTML5 (semantic, single-file SPA) |
| Styling | CSS3 (custom properties, Flexbox/Grid, animations, responsive) |
| Logic | Vanilla JavaScript (ES6+), no framework, no build step |
| State & Persistence | Central JSON state + `localStorage` (with Reset Demo Data) |
| AI Triage | Rule-based symptom → specialty engine with silent priority detection (simulated; ready for LLM swap-in) |
| Voice Input | Simulated voice-to-symptom capture |
| OCR | Simulated multi-shot extraction with human verification |
| Design | Medical teal palette, role-coded accent colors, WhatsApp-style chat |

> Why no libraries? One file means zero setup, zero network risk, and instant judging.

## 🚀 Getting Started

No installation, build step, or server required.

```bash
git clone https://github.com/<your-username>/doctor-connect.git
cd doctor-connect
open doctor_connect_prototype_Final.html      # macOS
start doctor_connect_prototype_Final.html     # Windows
xdg-open doctor_connect_prototype_Final.html  # Linux
```

Or just double-click the HTML file in any modern browser.
If something looks off, click **↻ Reset Demo Data** on the home screen.

## 🔑 Demo Accounts

| Role | ID | Name | Email | Password |
|---|---|---|---|---|
| Patient | `PT-1001` | Nusrat Jahan | `nusrat@patient.com` | `1234` |
| Doctor | `DC-2001` | Dr. Farhana Yasmin | `farhana@doctor.com` | `1234` |
| Partner Lab | `PL-3001` | Ibn Sina Lab | `ibnsina@lab.com` | `1234` |
| Admin | n/a | System Admin | `admin@doctorconnect.com` | use autofill |

### 🎬 Suggested Demo Script (about 3 min)
1. **Patient:** pick symptom cards, see the AI specialist match, request a consultation.
2. **Doctor:** accept the request and open the patient's Medical Profile Drawer.
3. **Partner Lab:** push a verified report to `PT-1001`.
4. **Patient / Doctor:** watch the report appear instantly in both views.
5. **Admin:** approve a newly registered doctor's certificate.
6. **Bonus:** open the 🚨 Emergency Safety Check.

## 🔒 Privacy & Safety by Design

- Admins cannot see private chats or medical/lab reports, only basic profile data.
- AI never recommends medicine; it only matches verified specialists.
- Doctors are verified by an Admin before they can practice.
- Labs are admin-provisioned, so reports come only from vetted partners.
- Escrow protects patients from being charged for unanswered requests.
- Emergency path gives immediate 999 guidance.
- OCR is human-in-the-loop: patients confirm extracted values before saving.

## 🔮 Future Work

**Phase 1: Production foundation**
- [ ] Real backend (Node.js / Django REST + PostgreSQL)
- [ ] Secure auth (hashed passwords, JWT/OAuth, optional 2FA)
- [ ] End-to-end encrypted chat and records
- [ ] Server-side role-based access control with audit trails

**Phase 2: Real intelligence**
- [ ] LLM-powered triage (Bangla + English) with clinician-reviewed guardrails
- [ ] Real OCR with automatic biomarker parsing and range flagging
- [ ] Bangla speech-to-text
- [ ] AI-generated consultation summaries for doctors

**Phase 3: Payments & scale**
- [ ] bKash / Nagad / SSLCommerz for credits and payouts
- [ ] Video / audio consultations (WebRTC)
- [ ] Real-time chat (WebSockets) and push notifications
- [ ] Smart priority scheduling and live availability sync

**Phase 4: Ecosystem expansion**
- [ ] Native mobile apps (Flutter / React Native) with low-bandwidth mode
- [ ] E-prescriptions with pharmacy integration
- [ ] HL7 FHIR / lab APIs for hospital interoperability
- [ ] Wearable sync for home vitals
- [ ] BMDC integration for automated license verification
- [ ] Anonymised public-health analytics

**Compliance**
- [ ] Data-protection review for health data
- [ ] Clinical validation of triage logic with licensed physicians

## ⚠️ Disclaimer

Doctor Connect is a **hackathon prototype** for demonstration only. All patients, doctors, labs, and medical data are **fictional**. AI, OCR, voice, and payment features are **simulated**. It is not a medical device and must not be used for real diagnosis, treatment, or emergencies. In a real emergency, call **999**.

## 👨‍💻 Team

| Name | Role |
|---|---|
| Your Name | Role |
| Teammate | Role |
| Teammate | Role |

**Hackathon:** Event name · **Track:** Healthcare / HealthTech

---

*Built with 💚 to make healthcare connected, fair, and trustworthy.*
