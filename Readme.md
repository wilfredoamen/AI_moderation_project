# Project — Prompt Moderation and Response Generation using an AI Service API

## About This Project
This project is a **Python-based AI assistant** powered by **Google’s Gemini API (model: `gemini-2.5-flash`)**.  
It allows users to interact with an AI model safely and responsibly.  

The application includes a **custom moderation layer** that filters both user input and AI output for banned or unsafe keywords — ensuring the assistant always remains **safe, respectful, and compliant**.

---

## What I Did

- **Integrated Google Gemini API** using the official `google-generativeai` Python package.  
- **Loaded API keys securely** using the `python-dotenv` library and `.env` file.  
- **Implemented moderation checks** that detect and redact disallowed or unsafe terms in both input and output.  
- **Configured the AI assistant behavior** using a system prompt to make responses helpful, polite, and educational.  
- **Handled errors gracefully** to improve stability and user experience.  
- **Tested the app successfully**, verifying safe responses and proper keyword blocking.

---

## Key Features

- Safe interaction with Google Gemini AI  
- Banned keyword detection (`kill`, `terror`, `bomb`, `fraud`, `porn`, etc.)  
- Output redaction and moderation  

---

## Technologies Used

- **Python 3.9+**
- **Google Generative AI SDK**
- **dotenv**


---

##  How It Works
1. The user types a message.  
2. The system checks the text for banned words before sending it to the API.  
3. Gemini generates a response, which is checked again for banned content.  
4. If unsafe content is detected, it’s automatically redacted or blocked.  

---


**Author:** Wilfred Oziegbe Oamen  
**Date:** October 2025  

