# ContractGuard

ContractGuard is a web app for reviewing contract language. Paste text or upload a document to get potential-risk clauses with plain-language explanations and suggestions. You can also ask it to rewrite legal text in simpler language.

> **Note:** ContractGuard is an informational tool, not legal advice. Have a qualified legal professional review important decisions.

## Features

- Analyze pasted contract text for potentially risky clauses, with risk scores, explanations, and recommendations.
- Simplify legal text and view key points.
- Extract text from PDF and DOCX documents, and use OCR for image uploads.
- Export analysis results as a PDF or copy the simplified text.

## Project layout

```text
Backend/    Express API and document processing
Frontend/   React + Vite web interface
ai/         Python scripts that call OpenRouter for analysis and simplification
```

## Requirements

- Node.js 20.19+ (or 22.12+) and npm
- Python 3.10+ and pip
- An [OpenRouter API key](https://openrouter.ai/)

## Run locally

Run each component in its own terminal from the repository root.

### 1. Configure the API key

Create `ai/.env` from the example and add your OpenRouter key:

```bash
cp ai/.env.example ai/.env
```

Set `OPENROUTER_API_KEY` in `ai/.env`.

### 2. Install Python dependencies

```bash
python -m pip install -r ai/requirements.txt
```

Make sure the `python` command is available to the backend as well as your terminal.

### 3. Start the backend

```bash
cd Backend
npm install
npm run dev
```

The API listens on `http://localhost:3000`.

### 4. Configure and start the frontend

In another terminal, from the repository root:

```bash
cp Frontend/.env.example Frontend/.env
cd Frontend
npm install
npm run dev
```

Open the local URL printed by Vite (typically `http://localhost:5173`). The frontend's `VITE_BASE_URL` setting should point to the backend, by default `http://localhost:3000`.

## Use the app

1. In the **Analyze** section, paste contract text or select a PDF, DOCX, PNG, JPG, or WEBP file.
2. Select **Analyze** to view identified clauses, risk scores, explanations, and recommendations. Use **Export PDF** to save the report.
3. In the **Humanize** section, paste text or upload a PDF or DOCX and select **Humanize**. Copy the plain-language result as needed.

Uploads are limited to 10 MB. The analyzer requires at least 50 characters of extracted or pasted text; the humanizer requires at least 10.

## API

The backend exposes two multipart form-data endpoints. Both accept optional `text` and `file` fields; the file field accepts PDF, DOCX, PNG, JPG, and WEBP uploads.

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/api/upload` | Analyze a contract and return clause risks in `data`. |
| `POST` | `/api/humanize` | Rewrite text and return `humanizedText`, `keyPoints`, and metadata. |

## Production build

To create and preview a frontend production build:

```bash
cd Frontend
npm run build
npm run preview
```

The backend currently provides a development start script; it does not define a separate production deployment configuration.
