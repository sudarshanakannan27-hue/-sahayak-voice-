# Sahayak Voice

A voice-first bedside call system for hospital patients in India. The patient speaks in English, Tamil or Hindi (mixed speech works). The system classifies the request, shows it to the nurse with the room number, replies to the patient by voice, and escalates to the doctor if no one responds in time.

\#who it's for Many patients in government hospitals stay alone, with no family attender at the bedside, especially at night. If they feel pain, need water, need the washroom or have an emergency, they may have no one to call the nurse for them. Sahayak Voice lets them simply speak in Tamil, Hindi or English. The nurse sees the room, the request and its urgency, and the doctor is alerted if there is no response.

## Run

&#x20;   docker compose up --build

Open http://localhost:3000 (patient), /nurse and /doctor. Use Chrome. No API keys or .env file are needed.

## How it works

* Browser speech recognition turns speech into text. The browser may use its provider's online service for this. Our server never receives, records or stores audio.
* The server classifies the text with keyword rules (English, Tamil and Hindi words in English letters). If unsure, it picks a higher urgency.
* Alerts live in memory only. Restarting clears them.
* Escalation limits (seconds) are set in docker-compose.yml or .env.

## Limits

Assistive tool, not a replacement for the nurse call button. Not clinically tested. Speech accuracy varies with accent and noise. Needs internet for browser speech recognition.

