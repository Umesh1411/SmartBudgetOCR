# SnapBudget — Intelligent Receipt Processing & Expense Analytics

> Mobile expense management prototype combining receipt OCR, item categorization, manual and voice-based input, and an offline-first mobile application design.

[Architecture](#architecture) · [Quick start](#quick-start) · [API reference](#api-reference) · [Known limitations](#project-status-and-known-limitations) · [Team](#team-and-attribution)

## Why SnapBudget?

Manually recording each purchase is time-consuming and inconsistent. SnapBudget explores extracting line items from receipt photographs, assigning expense categories, and making spending information easier to review through a Flutter interface.

## Capabilities in this repository

| Component | Implementation |
| --- | --- |
| Receipt text extraction | PaddleOCR and OpenCV preprocessing |
| Local categorization | Product dictionary, MiniLM sentence embeddings and similarity-based fallback |
| Online receipt structuring | Gemini service using OCR text |
| Alternative inputs | FastAPI endpoints for typed expenses and audio transcription |
| Mobile experience | Flutter screens for scanning, review, dashboard, analytics, reports and account management |
| Data layer | SQLite storage, Firebase authentication and a synchronization service |

These are source-level capabilities; the complete mobile-to-server workflow has not yet been verified on a clean installation.

## Architecture

The solid paths below represent backend routes present in the repository. The dashed mobile connection is an intended integration that still needs endpoint and response alignment.

```mermaid
flowchart TD
  A[Flutter mobile interface] -. API integration pending .-> B[FastAPI server]
  B --> C{Input method}
  C -->|Receipt image| D[PaddleOCR and image preprocessing]
  D --> E{Receipt route}
  E -->|Local server processing| F[Item and vendor extraction]
  F --> G[Product dictionary and MiniLM embeddings]
  E -->|Online structuring| H[Gemini service]
  C -->|Text| I[Manual expense service]
  C -->|Audio| J[Whisper transcription]
  J --> I
  G --> K[Structured expense response]
  H --> K
  I --> K
  K -. Review and save pending end-to-end verification .-> L[Flutter review and dashboard]
  L --> M[SQLite local storage]
  M -. Intended synchronization .-> N[Remote data services]
```

Firebase Authentication is used by the mobile client. The current FastAPI routes do not establish a production authentication boundary.

## Receipt processing flow

```mermaid
flowchart LR
  A[Receipt photo] --> B[OCR text]
  B --> C[Extract item names and prices]
  C --> D{Known product?}
  D -->|Yes| E[Dictionary category]
  D -->|No| F[MiniLM similarity]
  F --> G[Category or fallback]
  E --> H[Itemized expenses]
  G --> H
  H --> I[Vendor and totals]
```

The local categorization route runs on the server; it should not be confused with fully on-device OCR.

## Technology stack

- **Mobile:** Flutter, Dart, Riverpod, GoRouter, SQLite, Firebase Authentication, Dio
- **API:** Python, FastAPI, Uvicorn, Pydantic
- **Vision / ML:** PaddleOCR, OpenCV, Sentence Transformers (all-MiniLM-L6-v2), faster-whisper
- **Optional online service:** Google Gemini

## Repository structure

```text
.
├── SmartBudgetOCR/             Flutter application
│   ├── lib/core/               Configuration, routing and UI infrastructure
│   ├── lib/features/           Screens and feature modules
│   ├── lib/services/           API, auth, local database and sync
│   ├── test/                   Flutter tests
│   └── pubspec.yaml
├── backend/
│   ├── main.py                 FastAPI entry point
│   ├── ocr_pipeline.py         OCR extraction
│   ├── receipt_parser.py       Item and price parsing
│   ├── gemini_service.py        Online structuring
│   ├── manual_input_service.py
│   ├── voice_input_service.py
│   ├── offline/                Categorization and embedding modules
│   └── requirements.txt
└── README.md
```

## Quick start

### Backend (development)

Python 3.11 is recommended by the original project setup. The current requirements include overlapping OpenCV packages and do not explicitly list all model dependencies; a clean-install dependency reconciliation is still needed.

```bash
git clone https://github.com/Umesh1411/SmartBudgetOCR.git
cd SmartBudgetOCR
python -m venv .venv
# macOS / Linux: source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -r backend/requirements.txt
python -m pip install sentence-transformers faster-whisper
cd backend
```

Copy `.env.example` to `.env` locally and supply your own Gemini API key if using the online route. Do not commit the actual value. The backend imports Gemini configuration on startup, so use a valid development configuration if initialization requires it.

```bash
python -m uvicorn main:app --reload
```

Open [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs) for the interactive API documentation. OCR and embedding models may download assets on first use.

### Flutter app

Use a Flutter release supporting the Dart SDK constraint in [pubspec.yaml](SmartBudgetOCR/pubspec.yaml) (Dart 3.9.2 or later within the supported major version). Configure your own Firebase project following the [environment setup](SmartBudgetOCR/ENV_SETUP.md).

```bash
cd SmartBudgetOCR
flutter pub get
flutter run --dart-define=BASE_URL=http://10.0.2.2:8000
```

The address above targets the host machine from the Android emulator. On a physical device use a suitable development-server address on a trusted network. Do not expose the development API to the internet. The mobile scan flow is not currently wired end-to-end.

## API reference

| Method | Route | Input / purpose |
| --- | --- | --- |
| GET | `/` | Backend status |
| POST | `/scan-receipt` | Multipart image (`file`); local OCR and categorization |
| POST | `/process_receipt` | Multipart image (`file`); Gemini-based structuring |
| POST | `/manual-expense` | JSON expense data |
| POST | `/voice-expense` | Multipart audio (`audio`) |

For a synthetic test receipt:

```bash
curl -X POST http://127.0.0.1:8000/scan-receipt -F "file=@sample-receipt.jpg"
```

Use Swagger UI for the current request/response schemas. Avoid real receipts containing personal or payment information during development.

## Project status and known limitations

This is a hackathon prototype rather than a production-ready financial application. The following items are open:

- Align Flutter's configured `/ocr/scan` and expense routes with the actual FastAPI routes; connect the scan UI.
- Resolve dependency duplication and record a successful clean installation.
- Replace receipt debug-file storage with safe temporary handling, validate uploads and add backend authentication before deployment.
- Verify data synchronization and analytics against real application state.
- Add parser regression tests, integration tests, representative anonymized receipt samples, and a reproducible evaluation for extraction and category accuracy.
- Add verified app screenshots and a demonstration after the integrated workflow is tested.

No OCR accuracy, latency, financial forecasting result or production-readiness guarantee is claimed here.

## Testing

The Flutter project includes a widget test, and the backend includes an offline engine test script. Run `flutter test` from the mobile folder after configuring dependencies. Review the backend test script before running it with model dependencies installed. No test run is asserted by this README.

## Security and privacy

- Keep API keys and private credentials out of the repository.
- Use your own Firebase development project and appropriate security rules.
- Never publish raw receipts, customer records or account data.
- The Gemini route sends extracted receipt text to an external AI service; use it only with appropriate consent and synthetic data during development.

## Team and attribution

Built as **FullStack-Roasters** at the VICSTA hackathon: Umesh Shinde, Sanskruti Sathe, Ritika Rambhad and Rehan Khan. This repository is a project portfolio copy; individual contributions should be documented once confirmed by the team.

Third-party tools and model assets retain their respective licenses. The repository does not currently include an explicit project license; don't assume redistribution rights beyond the owner's permission.
