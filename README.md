# BolKhata (बोलखाता) — Voice-First Kirana Munim for India

**Built for the Scaler × Wispr Flow Hackathon (Round 2)**

BolKhata is a bilingual (Hindi, Hinglish, and Indian English) voice-first accounting ledger built for India's 13+ million neighborhood kirana shopkeepers who cannot type into complex English accounting apps while weighing goods and handling customers.

## Key Features
- **Zero-Secret-Key Architecture:** Starts immediately with full voice capture, spoken Hindi/Hinglish Text-to-Speech responses, and real-time khata management without requiring any API keys. Displays a clear `"AI Key: Not Set"` indicator when running in built-in offline mode, with an optional browser-local Gemini key setting.
- **Multi-Item Shopkeeper Arithmetic:** Understands natural sentences like *"Ramesh bhai ke 90 rupaye cheeni aur 150 rupaye tel udhaar likh lo"*, automatically sums `90 + 150 = ₹240`, updates Ramesh Bhai's net due, and speaks the updated balance aloud.
- **Spoken Hindi Number & Script Normalization:** Parses `dedh sau` (`150`), `dhai sau` (`250`), `saade teen sau` (`350`), Devanagari digits (`०-९`), and transliterates Devanagari customer names into canonical accounts so duplicate ledgers are never created.
- **Colloquial Shopkeeper Queries:** Answers *"Bolo aaj ki kitni bikri hui"*, *"Total udhaar batao"*, *"Har nagad bikri batao kitni hui"*, *"Aaj ka poora galla hisaab batao"*, and supports multi-turn clarification when an amount is omitted.
- **One-Tap WhatsApp Reminders & CSV Export:** Generates pre-filled Hindi/Hinglish payment reminders and downloadable CSV ledger statements.

## Run Locally with Docker (One Command)

    docker compose up

Then open **http://localhost:8080** in Google Chrome.
