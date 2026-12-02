# Major

Four small Python experiments that chat with a **local Mistral 7B model** served by LM Studio, adding extras such as PDF OCR, a Tkinter GUI and YouTube search.

## What it does

All scripts talk to an OpenAI-compatible server at `http://localhost:1234/v1` (LM Studio's local server) and use the model `TheBloke/Mistral-7B-Instruct-v0.2-GGUF/mistral-7b-instruct-v0.2.Q4_K_S.gguf`. Each script keeps the conversation in an in-memory `history` list and streams the reply.

| File | Description |
| --- | --- |
| `stringhistchat.py` | Basic terminal chatbot. A hard-coded string (text about the YouTube Data API) is appended to the chat history as context. |
| `YTretirevendinfo.py` | Terminal chatbot. For each topic you type, it searches YouTube (Data API v3) and prints up to 3 video links; the model is also in the conversation. |
| `tessractocrstrictpy.py` | Reads `aotq&a.pdf`, runs Tesseract OCR on every page, saves the text to `extracted_text.txt`, appends it to the chat history, then starts a terminal chat. |
| `tkinterOCCHAT1.py` | Same OCR idea with a Tkinter window ("Rizvite Study Assistant"): a **Load PDF** button, a chat box and a **Send** button. |

## Tech stack

Python, `openai` client (pointed at LM Studio), PyMuPDF (`fitz`), `pytesseract` + Pillow, Tkinter, `google-api-python-client`.

## Setup

1. Install [LM Studio](https://lmstudio.ai/), download the Mistral 7B Instruct v0.2 GGUF model above and start its local server on port 1234.
2. Install Python packages (there is no requirements file in the repo):
   ```bash
   pip install openai pymupdf pytesseract pillow google-api-python-client
   ```
3. For the OCR scripts, install the [Tesseract](https://github.com/tesseract-ocr/tesseract) program and make sure it is on your PATH.
4. For `YTretirevendinfo.py`, create your own YouTube Data API v3 key and set it as the `YOUTUBE_API_KEY` environment variable (the script reads it from there).

## Run

```bash
python stringhistchat.py
python YTretirevendinfo.py
python tessractocrstrictpy.py   # expects aotq&a.pdf in the same folder
python tkinterOCCHAT1.py
```

## Notes and limitations

- These are learning scripts: no tests, no error handling, and the PDF `aotq&a.pdf` used by `tessractocrstrictpy.py` is not included in the repo.
- The whole OCR text is sent to the model as one message, so long PDFs may exceed the model's context window.
- Security: an older version of `YTretirevendinfo.py` had an API key written in the code; that key has been removed and should be treated as revoked. The script now reads `YOUTUBE_API_KEY` from the environment.
