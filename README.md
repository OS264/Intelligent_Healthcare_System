<div align="center">

# HealthCare AI

**Make sense of how you feel.**

Check symptoms, ask a health question, get a lab report explained and find care nearby, in plain words.

### [Open the live app](https://healthcare-ai-en9e.onrender.com)

![HealthCare AI home page](screenshots/home.png)

</div>

> **Not medical advice.** AI answers can be wrong. Always check with a qualified doctor, and call your local emergency number in an emergency.

## Watch the launch video

[![Play the HealthCare AI launch video](screenshots/launch-video.jpg)](launch-video.mp4)

One minute, with sound. The booking shown is a preview. Music by Sascha Ende ([ende.app](https://ende.app)), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## What it does

| Tool | What you get |
|---|---|
| **Check symptoms** | Pick 2 to 5 symptoms by search or body area. The AI explains the likely cause, home care, diet, warning signs and which specialist to see |
| **Ask a question** | Type or speak in English, Hindi or Marathi. Answers can be read aloud where the browser supports it |
| **Explain a report** | Upload a PDF, JPG or PNG up to 10 MB and get the results in plain language |
| **Find care nearby** | Hospitals and clinics around you on a 3D radar, nearest first, with Google Maps directions |
| **Book a consultation** | A walkthrough of an online booking: visit details, UPI QR code and confirmation. It is a preview, so no real appointment or payment is made |

## Screenshots

| Check symptoms | Ask a question |
|---|---|
| ![Choosing symptoms by body area](screenshots/symptoms.png) | ![A chat answer with warning signs](screenshots/chat.png) |

![Uploading a lab report](screenshots/report.png)

## How it works

```mermaid
flowchart LR
    U[Browser: React app] --> A[FastAPI backend]
    A -->|Symptoms, chat, PDF text| T[Text model on Groq]
    A -->|Report images| V[Vision model on Groq]
    A -->|Nearby care| O[OpenStreetMap]
    A -->|Prediction API| M[scikit-learn model]
```

- **Two AI models.** `gpt-oss-120b` handles symptoms, chat and PDF reports. `qwen3.8-27b` reads report images.
- **A prediction model of our own.** A scikit-learn SVC covers 132 symptoms and 41 conditions through a separate API that needs no AI provider.
- **Live map data.** Places come from the OpenStreetMap Overpass API, and the search widens when nothing is close.
- **Rate limits** on the AI, map and booking requests protect the service from overuse.

## Tech stack

| Part | Built with |
|---|---|
| **Frontend** | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, three.js, Motion |
| **Backend** | Python 3.11, FastAPI, Uvicorn |
| **AI** | Groq |
| **Machine learning and data** | scikit-learn, pandas, NumPy |
| **Documents and images** | PyMuPDF, qrcode |
| **Services** | OpenStreetMap Overpass API, Google Translate, Gmail |
| **Hosting** | Docker, Render |

## Good to know

- Reports and chat messages are sent to Groq for processing. Remove names and ID numbers before you upload a report.
- In the booking preview, the doctors are examples and the meeting link does not open a real meeting. Please don't send real payments.
- Hindi and Marathi answers use Google Translate, which is sometimes unavailable.

## Team

**Omar Shaikh**, AI Engineer and Full Stack Developer<br>
Multimodal AI and API integration, agentic workflow design, chatbot, medical report analyzer, backend and full-stack orchestration<br>
[GitHub](https://github.com/OS264) | [shaikhomar264@gmail.com](mailto:shaikhomar264@gmail.com)

**Shoheb Amjad Attar**, AI Engineer and System Architect<br>
Multimodal AI integration, LLM-based clinical reasoning, system architecture, telemedicine workflow, backend and full-stack orchestration<br>
[GitHub](https://github.com/shohebattar428) | [shohebattar428@gmail.com](mailto:shohebattar428@gmail.com)

## Get the full project

The source code, presentation, project report and technical documentation are available on request. Email [shaikhomar264@gmail.com](mailto:shaikhomar264@gmail.com).

## License

[MIT](LICENSE)
