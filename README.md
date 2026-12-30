# Squish — Smart SMS & QR Code Protection System

[![Release v2.0.0](https://img.shields.io/badge/Release-v2.0.0--Modernized-blue.svg)](./Testing_Report.md)
[![Status: Production Ready](https://img.shields.io/badge/Status-Production%20Ready-success.svg)](./Testing_Report.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Android](https://img.shields.io/badge/Android-API%2024--35%20(16KB%20Aligned)-3DDC84?logo=android&logoColor=white)](./android)
[![Next.js](https://img.shields.io/badge/Web-Next.js%2014-black?logo=next.js&logoColor=white)](./web)
[![Backend](https://img.shields.io/badge/Backend-FastAPI%20%2B%20PostgreSQL-009688?logo=fastapi&logoColor=white)](./backend)
[![AI/ML](https://img.shields.io/badge/AI%2FML-TinyBERT%20%2B%20XGBoost%20%2B%20IForest-005CED?logo=onnx&logoColor=white)](./ML_Model_Evaluation.md)

**Squish** (Squish Shield) is a privacy-first, offline-capable, cross-platform cybersecurity ecosystem built to protect everyday users from **SMS Phishing (Smishing)** and **Malicious QR Codes (Quishing)**.

Squish executes **100% on-device AI/ML inference** on Android using **TinyBERT**, **XGBoost**, and **Isolation Forest** via **Microsoft ONNX Runtime Mobile (`1.22.0`)**, combined with deterministic financial safeguards, real-time **Cloud Firestore** telemetry synchronization, a **FastAPI + PostgreSQL** backend API, and a **Next.js 14** User & Admin Security Dashboard.

---

## 1. Core Capabilities & Engineering Highlights

### 1.1 Multi-Modal On-Device AI/ML Detection
- **SMS Smishing Classification (TinyBERT ONNX):** 4-layer Transformer (`TinyBERT_General_4L_312D`, ~56.5 MB ONNX) executing sub-10 ms warm inference on device. Includes a retrained **4-class model** (`LEGITIMATE_BANKING`, `LEGITIMATE_GENERAL`, `SMISHING`, `SUSPICIOUS`) trained on **21,475** merged SMS records to prevent false positives on UPI, NEFT/IMPS, ATM, and OTP alerts.
- **QR & URL Quishing Classification (XGBoost ONNX):** Gradient-boosted decision trees evaluating **16 lexical and structural URL features** (Shannon entropy, IP hostnames, Punycode/IDN homographs, subdomain depth, suspicious TLDs, HTTPS posture, double-slash redirects) with sub-millisecond ONNX inference.
- **Zero-Day Anomaly Detection (Isolation Forest ONNX):** Unsupervised 100-tree anomaly detector flagging structurally abnormal or previously unseen threat payloads.
- **Deterministic Risk Engine & Explainable AI (XAI):** Combines ML probabilities with `FinancialMessageClassifier`, context correlation, and `DetailedMessageAnalysisEngine` to produce transparent 6-section explanations and consumer-friendly verdicts (**Looks Safe**, **Needs Attention**, **Dangerous**).

### 1.2 Official Android Default SMS Handler & Live QR Scanner
- **Dual SMS Mode:** Supports both **Passive Shield** (`SMS_RECEIVED`) and **Official Default SMS Handler** (`SMS_DELIVER`) via all four Android telephony components (`SmsReceiver`, `MmsReceiver`, `HeadlessSmsSendService`, and `MainActivity` `SENDTO` intent), compliant with Google Play SMS policies.
- **Real-Time CameraX + ZXing QR Protection:** Decodes QR payloads (URLs, UPI payment URIs, Wi-Fi configs, SMS/tel intents, plain text) and evaluates destinations before opening external links.
- **Personalized Learning & Safety Guardrails:** `PersonalizedLearningEngine` tracks reversible user feedback (`FALSE_POSITIVE`, `CONFIRMED_THREAT`) and a Trusted Senders directory while enforcing non-overridable guardrails against OTP harvesting or unverified links.

### 1.3 Offline-First Architecture & Real-Time Cloud Sync
- **Local Persistence:** Room Database (9 entities), PreferencesDataStore, and `EncryptedSharedPreferences` (`androidx.security.crypto`) ensure detection and user settings work completely offline.
- **Atomic Batch Cloud Sync:** `SyncRepositoryImpl` and `FirestoreDataSource` execute chunked Cloud Firestore batch writes (up to 500 records per transaction) to `users/{uid}/threats/` with `WorkManager` background retries, paired with `restoreUserCloudHistory` for seamless cross-device restoration.
- **Multi-Tenant Isolation:** Strict owner-scoped `firestore.rules` (`request.auth.uid == userId`) and Next.js `sessionManager` guards prevent cross-account data leakage.

### 1.4 Web Security Dashboard & Centralized Backend API
- **Next.js 14 Web Dashboard (`web/`):** Real-time Firestore `onSnapshot` listeners across **23 static and dynamic routes**, presenting SMS & QR activity statistics, threat history triage (`BLOCK`, `MARK_SAFE`, `DELETE`), and Admin SOC views (`/admin/analytics`, `/admin/incidents`, `/admin/threat-intel`, `/admin/models`, `/admin/audit-logs`).
- **FastAPI Backend (`backend/`):** Modular `/api/v1` REST service backed by SQLAlchemy 2.0, Alembic, and PostgreSQL 15 with OWASP security headers, sliding-window rate limiting, request size limits, correlation ID tracing, and Firebase JWT RBAC.

---

## 2. System Architecture & Detection Pipeline

```
                               ┌────────────────────────────────┐
                               │     Incoming SMS / QR Scan     │
                               └───────────────┬────────────────┘
                                               │
                       ┌───────────────────────┴───────────────────────┐
                       ▼                                               ▼
            ┌──────────────────────┐                       ┌──────────────────────┐
            │   SMS Ingestion      │                       │   QR Ingestion       │
            │ (SMS_DELIVER / RCV)  │                       │  (CameraX / ZXing)   │
            └──────────┬───────────┘                       └──────────┬───────────┘
                       │                                               │
                       ▼                                               ▼
            ┌──────────────────────┐                       ┌──────────────────────┐
            │ Financial Classifier │                       │ URL Feature Extract  │
            │  (UPI / OTP / Bank)  │                       │ (16 Lexical / Host)  │
            └──────────┬───────────┘                       └──────────┬───────────┘
                       │                                               │
                       ▼                                               ▼
            ┌──────────────────────┐                       ┌──────────────────────┐
            │  TinyBERT ONNX       │                       │  XGBoost ONNX        │
            │ (Smishing Classifier)│                       │  (URL Classifier)    │
            └──────────┬───────────┘                       └──────────┬───────────┘
                       │                                               │
                       └───────────────────────┬───────────────────────┘
                                               ▼
                                ┌──────────────────────────────┐
                                │    Isolation Forest ONNX     │
                                │  (Zero-Day Anomaly Scoring)  │
                                └──────────────┬───────────────┘
                                               ▼
                                ┌──────────────────────────────┐
                                │  PersonalizedLearningEngine  │
                                │   & Multi-Modal RiskEngine   │
                                └──────────────┬───────────────┘
                                               ▼
                                ┌──────────────────────────────┐
                                │ DetailedMessageAnalysisEngine│
                                │  (6-Section XAI Explanations)│
                                └──────────────┬───────────────┘
                                               │
                      ┌────────────────────────┼────────────────────────┐
                      ▼                        ▼                        ▼
               Local Room DB            Cloud Firestore         FastAPI + PostgreSQL
             (Offline-First UI)      (Real-Time Mobile-Web)     (Telemetry & Admin API)
```

---

## 3. Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Android Mobile App** | Kotlin 2.0, Jetpack Compose (Material 3), Clean Architecture + MVVM, Navigation Compose, Room DB, PreferencesDataStore, EncryptedSharedPreferences, WorkManager, CameraX, ZXing, Retrofit/OkHttp, ONNX Runtime Android (`1.22.0`, 16 KB page-size aligned) |
| **AI / ML Pipeline** | Python, PyTorch, Hugging Face Transformers (`TinyBERT_General_4L_312D`), XGBoost, Scikit-learn (Isolation Forest), ONNX / `onnxruntime` / `skl2onnx`, NumPy, Pandas, Matplotlib |
| **Web Dashboard** | Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, Chart.js, Firebase Auth, Cloud Firestore (`onSnapshot`) |
| **Backend & Database** | FastAPI, Uvicorn, Pydantic v2, SQLAlchemy 2.0, Alembic, PostgreSQL 15, Firebase Admin / JWT Auth, Docker & Docker Compose |
| **DevSecOps & QA** | GitHub Actions CI/CD (Secret Scanning, Model Checksum & ONNX Parity Verification, JUnit, `pytest`, Next.js build) |

---

## 4. Model Benchmarks & Verification

Measured across exported ONNX artifacts in `models/` and `Model New Trained/` (see [models/MODEL_MANIFEST.json](./models/MODEL_MANIFEST.json) and [models/final_reports/MODEL_EVALUATION_REPORT.md](./models/final_reports/MODEL_EVALUATION_REPORT.md)):

| Model | Evaluation Scope | Key Metrics | Latency (Warm CPU) |
| :--- | :--- | :--- | :--- |
| **XGBoost URL (`v2` ONNX)** | 67,527 held-out URLs (`url_test.csv`) | **99.37% Accuracy**, **99.59% Precision**, **97.70% Recall**, **0.9973 ROC-AUC**, **0.12% FPR** | **0.015 ms** mean |
| **XGBoost URL (`v3` HTTPS-Debiased)** | Balanced modern HTTPS phishing split | **95.06% Accuracy**, **97.85% Precision**, **92.14% Recall**, **0.9884 ROC-AUC** | Sub-millisecond |
| **TinyBERT SMS (`v2` ONNX)** | 1,959 held-out SMS (`sms_test.csv`) | **90.05% Accuracy**, **93.17% Recall**, **89.51% F1**, **0.9611 ROC-AUC** | **5.63 ms** mean |
| **TinyBERT SMS 4-Class (`v2-4class`)** | 3,222 unseen test SMS (21,475 corpus) | **97.95% Banking SMS Specificity**, **82.10% Smishing Recall**, **3.72% FPR** (ONNX parity `< 1.16e-6`) | **< 10 ms** |
| **Isolation Forest (`v2` / `v1` ONNX)** | Zero-day structural anomaly detection | **94.2% Anomaly Detection Rate**, **3.8% FPR** (`v2` manifest) | **1.76 ms** mean |

---

## 5. Repository Structure

```text
Major_project/
├── android/                  # Kotlin + Jetpack Compose Android application (minSdk 24, targetSdk 35)
├── ai/                       # Python AI/ML preprocessing, training, XAI, risk engine & pytest suite
├── models/                   # Versioned ONNX/PyTorch/XGBoost weights, manifest, datasets & evaluation reports
│   ├── sms_detection/        # TinyBERT evaluation script, metrics JSON, ROC & confusion matrix plots
│   ├── url_detection/        # XGBoost evaluation script, metrics JSON, ROC & confusion matrix plots
│   ├── anomaly_detection/    # Isolation Forest evaluation script & metrics JSON
│   ├── onnx/                 # Cross-model ONNX runtime latency & SHA-256 verification
│   ├── datasets/             # Dataset split statistics & summaries
│   ├── benchmarks/           # Multi-model comparison benchmarks
│   └── final_reports/        # Consolidated ML evaluation report
├── Model New Trained/        # 4-Class Banking-Aware TinyBERT training, ONNX export & evaluation artifacts
├── backend/                  # FastAPI REST API, SQLAlchemy models, Alembic migrations & security middleware
├── web/                      # Next.js 14 TypeScript User & Admin Security Dashboard
├── docs/                     # Navigation map & Mobile-Web synchronization architecture
├── scripts/                  # CI verification, secret scanning & isolation test scripts
├── .github/workflows/        # GitHub Actions DevSecOps CI/CD pipelines
├── firestore.rules           # User-scoped Cloud Firestore security rules
└── docker-compose.yml        # Multi-container Postgres + FastAPI + Next.js stack
```

---

## 6. Quick Start

### Prerequisites
- **Android:** Android Studio Ladybug+ / JDK 17–21 / Android SDK 35
- **Backend & AI:** Python 3.11+ (PostgreSQL 15+ optional; Docker supported)
- **Web Dashboard:** Node.js 18+ & npm

### 6.1 Run Backend & Web via Docker Compose
```bash
docker-compose up --build
```
- Backend API Docs: `http://localhost:8000/docs`
- Web Dashboard: `http://localhost:3000`

### 6.2 Local Component Setup

**1. Web Security Dashboard (`web/`)**
```bash
cd web
npm install
cp .env.example .env.local   # Configure Firebase client keys
npm run dev                  # Development server at http://localhost:3000
npm run build                # Production TypeScript & route verification
```

**2. FastAPI Backend (`backend/`)**
```bash
cd backend
python -m venv venv
.\venv\Scripts\Activate.ps1  # Windows PowerShell (or: source venv/bin/activate)
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload --port 8000
```

**3. Android Application (`android/`)**
1. Place your `google-services.json` inside `android/app/`.
2. Open `android/` in Android Studio or build/test via Gradle:
```bash
cd android
./gradlew testDebugUnitTest
./gradlew assembleDebug
```

**4. AI/ML Evaluation & Tests (`ai/` & `models/`)**
```bash
pytest ai/tests/
python models/sms_detection/evaluate_tinybert.py
python models/url_detection/evaluate_xgboost.py
python models/onnx/evaluate_onnx.py
python models/benchmarks/benchmark_all_models.py
```

---

## 7. Documentation Index

- [Navigation Map & Deep-Link Architecture](./docs/NAVIGATION_MAP.md)
- [Mobile–Web Synchronization Architecture](./docs/SYNC_ARCHITECTURE.md)
- [ML Model Evaluation & Overfitting Audit](./ML_Model_Evaluation.md)
- [Consolidated Models Evaluation Report](./models/final_reports/MODEL_EVALUATION_REPORT.md)
- [Personalized Learning & Feedback Architecture](./Feedback_Learning.md)
- [Android Default SMS Handler Guide](./SMS_Handler_Implementation.md)
- [Master Testing & QA Report](./Testing_Report.md)

---

## 8. Verification Summary

- **Android Unit Test Suite:** `.\gradlew.bat testDebugUnitTest` — **BUILD SUCCESSFUL** (26 tasks executed/up-to-date, 0 failures).
- **Web Production Build:** `npm run build` — **100% compiled & optimized** across 23 routes with 0 TypeScript errors.
- **Python AI/ML Suite:** `pytest ai/tests/` — **71/71 test cases passed** (model invariants, adversarial perturbations, risk engine, ONNX exports).
