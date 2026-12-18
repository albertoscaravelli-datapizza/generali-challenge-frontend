# Generali — Frontend challenge materials

This repository provides a FastAPI mock backend, PDFs and instructions for the Generali employee pilot. You build the frontend in **React and TypeScript**. The expected effort is approximately **four hours**.

Read [the challenge instructions](CHALLENGE.md) for requirements, use of Claude Code, deliverables and submission. The deadline is specified in the email accompanying the challenge.

## Getting the materials

Clone this repository after receiving access:

```bash
git clone https://github.com/albertoscaravelli-datapizza/generali-challenge-frontend.git
cd generali-challenge-frontend
```

Run the following commands from this repository's root, or from the root of an extracted ZIP download. This package contains the supplied backend, PDFs and participant instructions. Assessment rubrics and example participant solutions are not included.

## Starting the backend

With Docker and Docker Compose:

```bash
docker compose up --build
```

- API: [http://localhost:8000/api](http://localhost:8000/api)
- Swagger: [http://localhost:8000/docs](http://localhost:8000/docs)
- Accepted PDFs: `backend/data/pdfs/bitcoin.pdf`, `unix.pdf` and `attention_is_all_you_need.pdf`.

Use a separate local instance for each participant and the same hostname (`localhost`) for frontend and backend. Port 8000 must be available. To stop the backend:

```bash
docker compose down
```

Alternatively, with Python 3.12:

```bash
cd backend
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[test]'
python -m uvicorn src.app:app --reload --host 127.0.0.1 --port 8000
```

You can create your frontend in a subdirectory or a separate repository. Document how to configure the backend URL and start both components. A frontend Dockerfile is required; Docker Compose for the frontend is optional.

## Login and cookies

`POST /api/auth/login` accepts `{"user_id":"test-user"}` and sets the HttpOnly `user_id` cookie. User IDs must contain 1–100 alphanumeric characters, hyphens or underscores; invalid input returns 422. Passwords and registration are not provided.

The other APIs require the cookie. Include credentials in frontend requests, for example `credentials: "include"` with `fetch`; the browser manages the HttpOnly cookie. When displaying a protected PDF, consider how the viewer sends the cookie. Document any development proxy configuration. Do not alternate between `localhost` and `127.0.0.1` across frontend and backend.

## API

| Endpoint | Behaviour |
| --- | --- |
| `POST /api/documents/` | Multipart request with the repeatable `files` field. Accepts only the contents of the three supplied PDFs, recognised by SHA-256. Returns `documents` with IDs and metadata. |
| `GET /api/documents/?limit=20&offset=0` | Paginated document list. `limit` must be between 1 and 100; `offset` must be non-negative. |
| `GET /api/documents/{id}` | Document metadata. |
| `GET /api/documents/{id}/file` | PDF for preview or download. |
| `POST /api/chat/` | Body: `{"query":"Summarise the document"}`. Returns `application/x-ndjson`. The query must be non-empty and at most 10,000 characters. |
| `GET /api/chat/?limit=20&offset=0` | History for the user identified by the cookie. Each item represents one question/answer exchange. |
| `GET /api/chat/{id}` | Exchange details, including `query`, `response` and citations when available. |

The input model accepts an optional `history` field, but the mock generator does not use it. See Swagger for input schemas and HTTP errors. Streaming events are described below.

## NDJSON stream and citations

Each newline-terminated line contains one JSON object. Network chunks can contain partial lines or several lines; chunks do not necessarily correspond to events.

```json
{"type":"content","delta":"Progressively generated text"}
{"type":"citations","references":[{"document_id":"...","filename":"bitcoin.pdf","page_number":1,"text_quote":"...","bounding_regions":[{"page_number":1,"rects_in":[[1.0,2.0,3.0,0.5]]}]}]}
```

- `content`: append `delta` to the answer. Content includes Markdown and HTML; the challenge requires XSS-safe rendering.
- `citations`: associate `references` with the correct request's answer. This event is not emitted when no documents have been uploaded. A references list can also be empty.
- `error`: generator errors can arrive as `{"type":"error","message":"..."}` within an HTTP 200 response. This is distinct from HTTP and transport errors.
- There is no `done` event: normal completion is signalled by stream closure. The exchange is saved to history when generation finishes. An interrupted response does not guarantee a complete history record.

Each reference includes a document, page, quoted text and `bounding_regions`. Page numbering starts at 1. Each `rects_in` rectangle is `[x, y, width, height]` **in inches**, with the origin at the top left. Multiple regions and rectangles are possible. Coordinates are not normalised to the range 0–1. For overlays, account for the scale and dimensions of the displayed page. The challenge also permits understandable textual coordinates.

## Mock limitations

- Text and citations are predefined and selected randomly. They do not measure semantic relevance or AI model quality. The supplied mock responses are in English.
- Documents are shared within an instance; history is filtered by `user_id`. Login checks only an identifier's presence and format and is not real authentication. Each participant uses a separate local instance.
- Documents and history are held in memory and disappear on restart. Document deletion is not provided; restart the backend to begin with an empty state.
- History contains individual exchanges, not backend-managed multi-turn conversations.
- A supplied PDF is recognised by content even if renamed, and is returned with its canonical filename. `page_count` contains the supplied PDF's page count.

These behaviours are part of the supplied backend. Document them in your README when they affect your frontend.

## Backend checks

After installing locally with the `test` extra, run from the `backend` directory:

```bash
python -m pytest -q
```

The suite covers login and validation, route protection, upload, pagination, PDF retrieval after renaming, metadata, streaming with bounding regions and history storage. These API checks do not replace frontend checks on cookies, rendering, interruptions and state management.

The page counts for the three PDFs are fixed dataset metadata in `backend/src/utils.py`. Material maintainers must update these values if they replace the PDFs.
