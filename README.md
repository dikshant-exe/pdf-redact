# PDF Submission-ID Masking Prototype

A small FastAPI service that accepts a PDF and draws white rectangles over a specific submission-ID label and a first-page “Document Details” area.

## Endpoint

### `POST /redact`

Send a multipart form field named `file`. The endpoint returns a PDF response.

```bash
curl -X POST "https://YOUR-DEPLOYMENT.vercel.app/redact" \
  -F "file=@document.pdf" \
  --output masked-document.pdf
```

## Run locally

Requires Python 3.10+.

```bash
git clone https://github.com/dikshant-exe/pdf-redact.git
cd pdf-redact
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn api.redact:app --reload
```

Open [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs) for the interactive API documentation.

## Stack

- Python
- FastAPI
- PyMuPDF
- Vercel

## Important security limitation

**This version draws white rectangles over page content; it does not perform verified secure PDF redaction.** The original text or other underlying content may remain recoverable from the PDF. Do not use this prototype to conceal confidential, personal, legal, financial, or otherwise sensitive information.

A secure release needs true PDF redaction annotations, applied redactions, metadata cleanup, and tests that attempt to recover the original text and content.

---

Built by [Dikshant Shrestha](https://github.com/dikshant-exe).
