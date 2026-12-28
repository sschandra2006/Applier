# Applier 3.0 — Resume-First Chrome Extension & Application Assistant

[![License: ISC](https://img.shields.io/badge/License-ISC-blue.svg)](LICENSE)
[![Chrome Extension](https://img.shields.io/badge/Chrome-Manifest_V3-4285F4.svg?logo=googlechrome&logoColor=white)](extension/)
[![Backend](https://img.shields.io/badge/Backend-Node.js_%2B_FastAPI-339933.svg)](backend/)
[![Security](https://img.shields.io/badge/Vault-AES--256--GCM-informational.svg)](docs/security-and-privacy.md)

Applier 3.0 is a Chrome extension (Manifest V3) and backend service designed exclusively for two primary functions:
1. **Job-Specific Resume Generation:** Generates tailored, ATS-optimized LaTeX resumes using strictly verified candidate facts and confirmed answers.
2. **Application Form Autofill:** Automatically detects and fills application fields on third-party employer job portals currently open in Chrome, attaches the generated resume, and enforces an explicit human review barrier before submission.

---

## Key Capabilities

* **Canonical Professional Profile:** Users upload their resume once. Applier extracts, normalizes, and verifies candidate data, maintaining an immutable, reusable professional profile.
* **Job Requirement Analysis:** When opening any supported job page (Greenhouse, Lever, Workday, Ashby, Taleo, BambooHR, or generic portals), Applier extracts the job description, analyzes mandatory vs. preferred requirements, and matches requirements against verified candidate evidence.
* **Prioritized Missing-Information Engine:** If a job requires qualifications missing or ambiguous in the profile, Applier identifies the gaps and asks the user one focused question at a time. Confirmed answers are preserved with cryptographic provenance.
* **Zero-Hallucination Resume Generation:** Tailored resumes are compiled using ATS-friendly LaTeX templates (`ATS_SINGLE_COLUMN`, `TECHNICAL`, `MODERN_PROFESSIONAL`). Every single skill, bullet point, employer, and degree is strictly verified against candidate evidence. Unsupported claims cause immediate compilation rejection.
* **Secure Resume Vault:** Master resumes and tailored PDFs are encrypted at rest with **AES-256-GCM** and isolated by user ID.
* **Deterministic & Semantic Autofill:** Detects form inputs (text, textareas, selects, radio groups, checkboxes, file inputs) across single-page and multi-step forms, maps fields deterministically to verified facts, attaches the tailored resume, and visually highlights populated fields for inspection.
* **Pre-Submission Review Barrier:** Submission is impossible without explicit user confirmation. State machines persist across browser restarts, and ambiguous outcomes transition to `SUBMISSION_STATUS_UNKNOWN` to prevent duplicate submissions.

---

## System Architecture

```mermaid
graph LR
    subgraph Browser["Google Chrome"]
        EXT["Applier Extension (MV3)<br/>Popup & Side Panel"]
        CS["Content Script<br/>Detector, Mapper, Filler"]
        TAB["Active Job Tab<br/>(Greenhouse, Lever, etc.)"]
        EXT <--> CS
        CS <--> TAB
    end

    subgraph Backend["Applier Backend (Node.js/Express)"]
        AUTH["Auth & JWT"]
        PROF["Profile Service"]
        ORCH["Workflow Orchestrator<br/>(23 Steps)"]
        VAULT["Resume Vault<br/>(AES-256-GCM)"]
        ORCH --> PROF
        ORCH --> VAULT
    end

    subgraph AIService["AI Service (Python/FastAPI)"]
        MATCHER["Requirement Matcher"]
        GAPS["Missing-Info Engine"]
        TAILOR["Resume Tailorer"]
        VALIDATOR["Zero-Hallucination Validator"]
    end

    subgraph Storage["Persistence Layer"]
        MONGO[("MongoDB 7.0<br/>State & Profiles")]
        REDIS[("Redis<br/>Queue & Limits")]
        DISK[("Encrypted Vault Storage")]
    end

    EXT <-->|REST API + JWT| Backend
    Backend <-->|Internal API| AIService
    Backend --> MONGO
    Backend --> REDIS
    VAULT --> DISK
```

---

## Quick Start (Local Development)

### 1. Prerequisites
* **Node.js:** `v20.x` or higher
* **Python:** `3.11` or higher
* **MongoDB:** `7.0` running on `mongodb://127.0.0.1:27017/applier`
* **Google Chrome:** Version 116+ (Manifest V3 Side Panel API support)

### 2. Environment Configuration
Copy the provided environment templates:
```bash
cp backend/.env.example backend/.env
cp ai-service/.env.example ai-service/.env
```
*(Update `backend/.env` with your JWT secret, master encryption key, and Firebase credentials).*

### 3. Start Backend & AI Service
From the repository root:
```bash
# Install dependencies
cd backend && npm install
cd ../ai-service && pip install -r requirements.txt
cd ..

# Start both services concurrently
npm start
```
* Backend API runs on: `http://localhost:5000`
* Python AI Microservice runs on: `http://localhost:8000`

### 4. Build and Load Chrome Extension
```bash
# Build the content script bundle
npm run build:extension
```
1. Open Google Chrome and navigate to `chrome://extensions/`.
2. Enable **Developer mode** (toggle in upper right corner).
3. Click **Load unpacked** and select the `./extension` folder.
4. Open any job posting (e.g. Greenhouse or Lever) and click the Applier icon in the Chrome toolbar.

---

## Repository Scripts

| Command | Description |
| :--- | :--- |
| `npm start` | Concurrently starts the Backend and Python AI services |
| `npm run start:backend` | Starts only the Node.js backend server (`node server.js`) |
| `npm run start:ai` | Starts the Python FastAPI AI microservice |
| `npm run build:extension` | Builds the Chrome Extension content script bundle using `esbuild` |
| `npm test` | Runs the full test suite across Backend and AI Service |
| `npm run test:backend` | Runs the 8 Applier 3.0 Core Backend test suites |
| `npm run test:ai` | Runs the 111 Pytest suites in the AI Service |
| `npm run test:e2e` | Runs the 23-step Playwright Browser E2E automation test |
| `npm run benchmark` | Executes high-resolution latency and accuracy benchmarks |

---

## Documentation Index

Comprehensive engineering guides are available in the [`docs/`](docs) directory:

1. [Architecture Specification](docs/architecture/applier-3.0-architecture.md) — 23-step sequence, state machine, and data flow.
2. [Local Development Setup](docs/local-development-setup.md) — Step-by-step developer onboarding.
3. [Environment Variables Reference](docs/environment-variables.md) — Full configuration parameter reference.
4. [Database Migration Guide](docs/database-migrations.md) — MongoDB schemas, indexes, and migration scripts.
5. [Chrome Extension Guide](docs/chrome-extension-guide.md) — Manifest V3 architecture, build steps, and permissions.
6. [Resume Generation & Vault Guide](docs/resume-generation-guide.md) — LaTeX templates, provenance, and encryption.
7. [API Reference](docs/api-reference.md) — Backend REST endpoints and extension message protocol.
8. [Testing & Verification Guide](docs/testing-guide.md) — Unit tests, security audit, and Playwright verification.
9. [Deployment & Rollback Guide](docs/deployment-guide.md) — Production container deployment, health checks, and rollbacks.
10. [Security & Privacy Specification](docs/security-and-privacy.md) — Threat model, GDPR compliance, and Web Store privacy disclosures.

---

## License

ISC License — see [LICENSE](LICENSE).
