# KavachPay — Offline-First Vernacular UPI Scam-Shield & Guardian Co-Signer

**Code Relay 5.0 (IIT Bhubaneswar) · Web2 Track: AI for Bharat · Sub-Track 03: FinTech & Financial Inclusion**  
**Team:** BEST BROTHERS (Swayam Shoubin Sahoo & Shubham Shoubin Sahoo)

## Overview
KavachPay protects elderly, rural, and low-literacy UPI users from live call-coercion ("digital arrest", fake KYC) and malicious QR collect requests. Instead of relying on English text warnings, KavachPay intercepts risky payment intents locally, plays a vernacular audio alert (**Odia, Bengali, Hindi, English**), places a **15-minute cooling-off hold**, and requires a **1-tap SMS/WhatsApp co-sign from a linked Family Guardian**.

## Key Architecture & Pillars
- **TrueForge Deterministic Agent Harness:** Orchestrates `CallCoercionDetector`, `RiskScorer`, `GuardianEscalator`, and `AuditLedger` with strict guardrails.
- **Privacy & Consent (Compulsory):** Hashes payee VPAs locally via SHA-256 (zero contacts or bank PINs stored) with instant consent revocation and log purge.
- **Low-Bandwidth & Offline Edge Mode:** Runs local VPA/amount rules on-device during 2G/offline drops and queues encrypted SQLite audit logs for automatic sync.
- **3 Built-In Failure Drills:** (1) Offline network drop fallback, (2) 2 AM medical emergency override via DTMF `9` + Guardian OTP, and (3) Street-noise voice failure fallback to 1-digit DTMF keypad.

## Run Locally
```bash
py -m pip install -r requirements.txt
py -m streamlit run app.py
---

### Step 4: Run in VS Code Terminal & Deploy Live
1. Open the terminal inside VS Code (`Ctrl + ~`) and run:
   ```bash
   py -m pip install -r requirements.txt
   py -m streamlit run app.py