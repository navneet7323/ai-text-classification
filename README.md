# AI-Assisted Text Classification API

## Project Overview

This production-style REST API accepts text and uses Google Gemini AI to classify it as `Complaint`, `Query`, `Feedback`, or `Other`. It returns the predicted category, a confidence value, and a short explanation.


Repository name: **ai-text-classification-api**

## Problem Statement

Applications often receive unstructured user messages that need to be routed automatically. This service provides a single, validated API endpoint that turns message text into a consistent category for support queues, analytics, and workflows.

## Features

- Google Gemini structured text classification
- Strict category validation
- Confidence normalization and documented fallback handling
- Centralized validation and error middleware
- JSON body size limits
- Helmet security headers
- CORS support
- Basic rate limiting
- Morgan HTTP logging
- Jest and Supertest automated tests
- Ready-to-import Postman collection

## Technology Stack

- Node.js
- Express.js
- CommonJS JavaScript
- Official `@google/genai` SDK
- `dotenv`
- `express-validator`
- Helmet
- CORS
- Morgan
- Express Rate Limit
- Jest
- Supertest
- Nodemon

## Project Folder Structure

```text
ai-text-classification-api/
├── src/
│   ├── config/gemini.js
│   ├── controllers/classification.controller.js
│   ├── services/classification.service.js
│   ├── routes/classification.routes.js
│   ├── middlewares/error.middleware.js
│   ├── middlewares/not-found.middleware.js
│   ├── validators/classification.validator.js
│   ├── utils/confidence.js
│   └── app.js
├── tests/classification.test.js
├── postman/collection.json
├── .env.example
├── .gitignore
├── package.json
├── server.js
└── README.md
```

## Prerequisites

- Node.js 18 or newer
- npm 9 or newer
- A Google Gemini API key

## Installation

```bash
git clone <your-repository-url>
cd ai-text-classification-api
npm install
```

Copy the environment template:

```bash
cp .env.example .env
```

On Windows PowerShell, use:

```powershell
Copy-Item .env.example .env
```

## Environment Variables

```env
PORT=5000
GEMINI_API_KEY=your_gemini_api_key
NODE_ENV=development
GEMINI_MODEL=gemini-3.8-flash
GEMINI_TIMEOUT_MS=60000
TEXT_MAX_LENGTH=5000
```

Optional variables:

- `CORS_ORIGIN`: comma-separated allowed origins. If omitted, CORS allows all origins.
- `RATE_LIMIT_MAX`: maximum `/api` requests per 15-minute window. Default: `100`.

Never commit `.env` or the real API key.

## Obtain a Gemini API Key

1. Open Google AI Studio.
2. Sign in with a Google account.
3. Create or select an API project.
4. Generate a Gemini API key.
5. Add the key only to `.env` as `GEMINI_API_KEY`.

## Start the Application

Development mode:

```bash
npm run dev
```

Production mode:

```bash
npm start
```

The API is available at `http://localhost:5000`.

## API Endpoint

### POST `/api/classify`

Request:

```json
{
  "text": "I am unhappy with your customer service."
}
```

Response:

```json
{
  "success": true,
  "data": {
    "text": "I am unhappy with your customer service.",
    "category": "Complaint",
    "confidence": 0.95,
    "explanation": "The message expresses dissatisfaction with customer service."
  }
}
```

Allowed categories:

- `Complaint`
- `Query`
- `Feedback`
- `Other`

## Request Examples

Query:

```bash
curl -X POST http://localhost:5000/api/classify ^
  -H "Content-Type: application/json" ^
  -d "{\"text\":\"How can I reset my password?\"}"
```

PowerShell:

```powershell
Invoke-RestMethod -Method Post -Uri http://localhost:5000/api/classify `
  -ContentType 'application/json' `
  -Body '{"text":"How can I reset my password?"}'
```

## Error Responses

Validation error:

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request input.",
    "details": [
      {"field": "text", "message": "Text is required."}
    ]
  }
}
```

Invalid AI output:

```json
{
  "success": false,
  "error": {
    "code": "INVALID_AI_OUTPUT",
    "message": "Gemini returned invalid JSON"
  }
}
```

Status codes:

| Status | Meaning |
|---|---|
| 200 | Classification succeeded |
| 400 | Invalid request or JSON |
| 404 | Unknown route |
| 422 | Invalid or unusable Gemini output |
| 429 | Gemini provider rate limit |
| 500 | Missing API key or internal error |
| 503 | Gemini service unavailable |
| 504 | Gemini request timed out |

## Postman Testing

1. Import `postman/collection.json`.
2. Set `baseUrl` to `http://localhost:5000`.
3. Start the server.
4. Send each collection request.

## Automated Testing

```bash
npm test
```

Coverage:

```bash
npm run test:coverage
```

Gemini API calls are mocked in tests; no real API key is required for the test suite.

## How Gemini AI Is Used

The service creates one reusable Gemini client and sends a prompt plus the user text to the configured model. JSON MIME output is requested, the response is stripped of accidental code fences only for compatibility, parsed, and validated before being returned.

The service validates:

- `category` is one of the four allowed values
- `explanation` is a non-empty string
- `confidence` is a finite number in the range 0–1

## Classification Prompt

The prompt instructs Gemini to understand intent, choose exactly one category, return structured JSON, use no markdown, and avoid invented information. The model is configured with low temperature to improve deterministic JSON formatting.

## Confidence Score Calculation and Limitations

When Gemini supplies a finite numeric confidence, the API clamps it to `[0, 1]` and rounds it to two decimal places.

If Gemini omits or supplies a non-numeric confidence, the API uses a documented fallback:

| Category | Fallback |
|---|---|
| Complaint | 0.75 |
| Query | 0.75 |
| Feedback | 0.75 |
| Other | 0.60 |

These fallback values are **not statistical probabilities or calibrated confidence estimates**. They are fixed reliability indicators for handling incomplete model output. Model-provided confidence should also be interpreted cautiously because LLM confidence is not guaranteed to represent empirical probability.

## Architecture and Component Flow

```text
HTTP request
  -> Express route
  -> express-validator middleware
  -> controller
  -> classification service
  -> Gemini configuration/client
  -> response parsing and validation
  -> centralized error middleware
```

AI SDK logic remains in `src/services/classification.service.js` and `src/config/gemini.js`; controllers only coordinate validation and HTTP responses.

## Security Considerations

- API keys remain in environment variables.
- Helmet adds security headers.
- CORS can be restricted with `CORS_ORIGIN`.
- JSON request size is capped.
- Text length is server-configurable and validated.
- A basic rate limiter protects `/api` routes.
- Provider details are not exposed to API consumers.
- Centralized handlers return safe public errors.

For public deployment, add authentication, Redis-backed distributed rate limiting, provider secret management, request tracing, structured logs, and deployment-level request limits.

## Future Improvements

- Authentication and per-user authorization
- Redis distributed rate limiting
- Persistent classification history
- Prompt/model configuration management
- Observability and metrics
- Automated calibration of confidence scores
- Retry and circuit-breaker policies
- Batch classification endpoint
- Docker and CI/CD deployment

## Git and GitHub Preparation

Suggested repository description:

> AI-powered REST API built with Node.js, Express, and Google Gemini for classifying text as Complaint, Query, Feedback, or Other.

Suggested commit messages:

- `feat: initialize Express classification API`
- `feat: integrate Google Gemini structured classification`
- `test: add classification API unit and integration tests`
- `docs: add API setup and usage documentation`

Upload commands:

```bash
git init
git add .
git commit -m "feat: initialize AI text classification API"
git branch -M main
git remote add origin <your-github-repository-url>
git push -u origin main
```
#   a i - t e x t - c l a s s i f i c a t i o n 
 
 
