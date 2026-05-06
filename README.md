# Watson Medical Chatbot

A medical-purpose chatbot using IBM Watson Assistant with an HTML/CSS/JS frontend.

## Features
- Chat UI optimized for patient-friendly interaction
- Symptom prompt shortcuts (fever, headache, cough, etc.)
- Medical safety disclaimer at startup
- Emergency keyword detection on server side
- Conversation session management with Watson Assistant
- Appointment-ready structured summary panel (frontend notes)

## Prerequisites
- Node.js 18+
- IBM Cloud Watson Assistant service instance
- A configured Watson Assistant with dialog/actions for medical use cases

## Setup
1. Install dependencies:
   npm install

2. Copy environment file:
   copy .env.example .env

3. Fill `.env` values:
   - `WATSON_APIKEY`
   - `WATSON_URL`
   - `WATSON_ASSISTANT_ID`
   - `WATSON_VERSION` (keep default unless needed)

4. Start app:
   npm run dev

5. Open:
   http://localhost:3000

## Important Note
This application is a support tool and **not** a replacement for professional medical diagnosis or emergency services.
