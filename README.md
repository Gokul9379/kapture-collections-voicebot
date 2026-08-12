# Kapture Finance Voice AI Collections Agent ("Maya")

An automated outbound collections voicebot engineered on Vapi, OpenAI GPT-4o, Deepgram Nova-2, and ElevenLabs. Maya authenticates customers prior to debt disclosure and logs Promise-to-Pay (PTP) commitments or dispositions via webhooks.

---

## Architecture Overview
- **Orchestration:** Vapi
- **STT (Transcriber):** Deepgram Nova-2 (Target Latency: ~200ms)
- **LLM Engine:** OpenAI GPT-4o (Temperature: 0.1 for strict compliance adherence)
- **TTS (Voice Engine):** ElevenLabs ("Sarah")
- **Backend Server:** Node.js / Express Webhook Engine (tunnelled via ngrok)

---

## Technical Features & Compliance
1. **Strict Identity Verification:** Zero debt disclosure (amount, DPD, lender name) occurs until `verify_customer` returns `verified: true`.
2. **State Machine Execution:** Strict 5-stage transition regime (Greeting -> Auth -> Negotiation -> Action -> Wrap-up).
3. **Low Latency Target:** Structured to maintain end-to-end response turnarounds under 1.2 seconds.
4. **Actionable Resolutions:** Real-time webhook tool execution for logging PTP dates, sending payment SMS/WhatsApp links, and recording dispositions (`ALREADY_PAID`, `DO_NOT_CALL`, `WRONG_PERSON`).

---

## Quickstart Setup

### 1. Webhook Server Setup
```bash
# Navigate to the server folder
cd mock-server

# Install dependencies
npm install

# Start the Node Express webhook server
node server.js