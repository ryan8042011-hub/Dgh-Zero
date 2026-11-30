# Dgh-Zero Hybrid — Adversarial AI Auditor (#BuildHybridAI)

**Live Demo:** https://web.app

**Dgh-Zero Hybrid** is a web-based adversarial idea, code, and fact-checking stress-tester built with **Firebase AI Logic**, **Chrome Built-in AI (Gemini Nano)**, **Cloud Gemini (`gemini-3.5-flash-lite`)**, **Cloud Firestore**, and **Firebase App Check**.

## Features
- **Hybrid Inference Routing:**
  - **Prefer On-Device (`InferenceMode.PREFER_ON_DEVICE`):** Runs locally via Chrome Built-in AI (Gemini Nano) for privacy-first, zero-cost local inference with automatic cloud fallback.
  - **Deep Cloud Audit (`InferenceMode.PREFER_IN_CLOUD`):** Routes complex multi-step reasoning to Cloud Gemini for fast, deep adversarial critiques.
- **Adversarial Stress-Testing:** Evaluates startup pitches, security/code snippets, and factual claims with structured weak-point breakdowns and confidence scores.
- **Real-Time Telemetry & Persistence:** Displays active inference route (`on_device` vs `cloud`), response latency, and persists recent audits in **Cloud Firestore**.
- **Security:** Protected with **Firebase App Check (reCAPTCHA Enterprise)**.

## Tech Stack
- **Frontend:** React + Vite
- **AI SDK:** Firebase AI Logic (`firebase/ai`) — Gemini Nano + Gemini Cloud
- **Backend & Hosting:** Firebase Hosting, Cloud Firestore, Firebase App Check

## Run Locally
```bash
npm install
npm run dev
```
