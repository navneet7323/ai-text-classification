# AI-Assisted Text Classification API

An AI-powered REST API built using **Node.js, Express.js, and Google Gemini AI** that automatically classifies user-provided text into four categories: Complaint, Query, Feedback, or Other.

The API processes input text, identifies its intent using AI, and returns the predicted category, confidence score, and a short explanation.

**Repository Name:** `ai-text-classification-api`

---

## 1. Problem Statement

Applications and businesses receive different types of messages from customers, including complaints, questions, and feedback.

Manually identifying and categorizing these messages can take time. This project solves that problem by using Artificial Intelligence to automatically analyze and classify text messages into predefined categories.

The API provides a simple REST endpoint that accepts text and returns its classification.

## 2. Features

- AI-powered text classification using Google Gemini.
- Supports four categories: Complaint, Query, Feedback, and Other.
- Returns category, confidence score, and explanation.
- RESTful API using Express.js.
- Modular project architecture.
- Input validation and error handling.
- Centralized error-handling middleware.
- Environment variable configuration.
- Secure API key management.
- HTTP request logging.
- API rate limiting.
- Automated testing using Jest and Supertest.
- Postman collection for API testing.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| Node.js | Backend runtime |
| Express.js | REST API framework |
| JavaScript | Programming language |
| Google Gemini AI | Text classification |
| @google/genai | Gemini SDK |
| dotenv | Environment variables |
| express-validator | Input validation |
| Helmet | Security headers |
| CORS | Cross-origin requests |
| Morgan | HTTP request logging |
| Express Rate Limit | API rate limiting |
| Jest | Automated testing |
| Supertest | API endpoint testing |
| Nodemon | Development server |

## 4. Project Structure

```text
ai-text-classification-api/
│
├── src/
│   ├── config/
│   │   └── gemini.js
│   │
│   ├── controllers/
│   │   └── classification.controller.js
│   │
│   ├── services/
│   │   └── classification.service.js
│   │
│   ├── routes/
│   │   └── classification.routes.js
│   │
│   ├── middlewares/
│   │   ├── error.middleware.js
│   │   └── not-found.middleware.js
│   │
│   ├── validators/
│   │   └── classification.validator.js
│   │
│   ├── utils/
│   │   └── confidence.js
│   │
│   └── app.js
│
├── tests/
│   └── classification.test.js
│
├── postman/
│   └── collection.json
│
├── .env.example
├── .gitignore
├── package.json
├── server.js
└── README.md
```

## 5. Prerequisites

Before running the project, make sure you have installed:

- Node.js (18 or newer)
- npm
- Git
- Google Gemini API Key
- Postman (optional, for API testing)

## 6. Installation and Setup

**Step 1: Clone the repository**

```bash
git clone <your-github-repository-url>
```

**Step 2: Navigate to the project directory**

```bash
cd ai-text-classification-api
```

**Step 3: Install dependencies**

```bash
npm install
```

**Step 4: Create an environment file**

```bash
cp .env.example .env
```

For Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

## 7. Environment Variables

Create a `.env` file in the root directory.

```env
PORT=5000
NODE_ENV=development
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=your_supported_gemini_model
GEMINI_TIMEOUT_MS=60000
TEXT_MAX_LENGTH=5000
```

Replace `your_gemini_api_key` with your actual Google Gemini API key.

**Important:** Never upload your `.env` file or API key to GitHub.

### Getting a Gemini API Key

1. Visit [Google AI Studio](https://aistudio.google.com/).
2. Sign in using your Google account.
3. Generate a Gemini API key.
4. Copy the API key.
5. Add it to your `.env` file.

## 8. Running the Application

Start the development server:

```bash
npm run dev
```

Start the application in production mode:

```bash
npm start
```

The server will run at:

```text
http://localhost:5000
```

## 9. API Documentation

### Classify Text

**Endpoint:** `/api/classify`

**Method:** `POST`

**Content-Type:** `application/json`

**Request Body:**

```json
{
  "text": "I am unhappy with your customer service."
}
```

### Successful Response

**Status Code:** `200 OK`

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

### Supported Categories

| Category | Description | Example |
|---|---|---|
| Complaint | Expresses dissatisfaction | Your service is very poor. |
| Query | Asks a question or requests information | How can I reset my password? |
| Feedback | Provides suggestions or opinions | Your application is easy to use. |
| Other | Does not clearly fit the above categories | Have a nice day! |

## 10. API Request Examples

**Example 1: Complaint**

```json
{
  "text": "I received a damaged product and want a replacement."
}
```

**Example 2: Query**

```json
{
  "text": "How can I change my registered email address?"
}
```

**Example 3: Feedback**

```json
{
  "text": "Your website is user-friendly and easy to navigate."
}
```

**Example 4: Other**

```json
{
  "text": "Thank you for your support. Have a great day!"
}
```

The actual classification and confidence values are generated by the AI model and may vary.

## 11. Error Handling

The API validates incoming requests and handles errors using centralized middleware.

### Validation Error

**Status Code:** `400 Bad Request`

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request input.",
    "details": [
      {
        "field": "text",
        "message": "Text is required."
      }
    ]
  }
}
```

### Supported HTTP Status Codes

| Status Code | Description |
|---|---|
| 200 | Classification successful |
| 400 | Invalid request |
| 404 | Endpoint not found |
| 422 | Invalid AI response |
| 429 | API rate limit exceeded |
| 500 | Internal server error |
| 503 | AI service unavailable |
| 504 | AI request timeout |

## 12. How Google Gemini AI Is Used

Google Gemini AI is responsible for understanding the meaning and intent of the submitted text.

The classification process works as follows:

1. The client sends a text message to the REST API.
2. Express.js receives the request.
3. Input validation checks the submitted text.
4. The controller passes the validated text to the classification service.
5. The classification service sends the text to Google Gemini AI.
6. Gemini analyzes the text and predicts its category.
7. The AI response is parsed and validated.
8. The API returns the category, confidence score, and explanation.

### AI Classification Prompt

The application uses a structured prompt to guide Gemini AI.

The prompt instructs the model to:

- Understand the intent and meaning of the input text.
- Select exactly one of the four predefined categories.
- Generate a confidence value between 0 and 1.
- Provide a short explanation for the classification.
- Return the result in valid JSON format.
- Avoid additional text or Markdown formatting.

This approach helps maintain consistent and predictable API responses.

## 13. Confidence Score

The API returns a confidence value between `0` and `1`.

For example:

```json
{
  "category": "Complaint",
  "confidence": 0.95
}
```

A higher value represents stronger confidence reported by the model.

If the AI model does not return a valid numeric confidence value, the application uses a predefined fallback mapping.

These fallback values are documented in the confidence utility.

**Note:** The fallback values are not statistically calibrated probabilities. AI-generated confidence scores should also not be treated as guaranteed measures of classification accuracy.

## 14. Architecture and Request Flow

The project follows a modular architecture that separates responsibilities between different components.

```text
           Client / Postman
                  |
                  v
             POST Request
                  |
                  v
            Express Router
                  |
                  v
           Input Validation
                  |
                  v
              Controller
                  |
                  v
          Classification Service
                  |
                  v
            Google Gemini AI
                  |
                  v
         Response Parsing
                  |
                  v
          Response Validation
                  |
                  v
            JSON Response
```

### Main Components

- **Config:** Initializes and configures the Gemini AI client.
- **Routes:** Defines API endpoints.
- **Controllers:** Handles HTTP requests and responses.
- **Services:** Contains AI classification business logic.
- **Validators:** Validates incoming request data.
- **Middlewares:** Handles errors and unknown routes.
- **Utils:** Provides reusable confidence score handling.

## 15. Security and Error Management

The application implements several basic security and reliability measures:

- API keys are stored in environment variables.
- Helmet provides security-related HTTP headers.
- CORS controls cross-origin access.
- Request body size is restricted.
- Input validation prevents invalid requests.
- Rate limiting helps prevent excessive API requests.
- Centralized error middleware provides consistent error responses.
- Internal API credentials and sensitive error details are not exposed.

## 16. Testing

The project uses Jest and Supertest for automated testing.

Run the test suite:

```bash
npm test
```

Run tests with coverage:

```bash
npm run test:coverage
```

### Test Scenarios

- Successful Complaint classification.
- Successful Query classification.
- Successful Feedback classification.
- Successful Other classification.
- Missing text input.
- Empty text input.
- Invalid input type.
- Text exceeding maximum length.
- Gemini API failure.
- Invalid AI response.
- Missing API key.
- Unknown API endpoint.

Gemini API requests are mocked during automated testing, so a real API key is not required to execute the test suite.

## 17. Postman Collection

A Postman collection is included in the `postman` directory.

**File:** `postman/collection.json`

To test the API:

1. Open Postman.
2. Import the collection.
3. Set the `baseUrl` variable to `http://localhost:5000`.
4. Start the Node.js server.
5. Execute the available API requests.

The collection includes successful classification and invalid input scenarios.

## 18. Future Improvements

Some possible improvements for future versions include:

- User authentication and authorization.
- Database integration for classification history.
- Batch text classification.
- Advanced AI prompt management.
- Improved confidence calibration.
- Redis-based distributed rate limiting.
- Docker containerization.
- CI/CD pipeline integration.
- API monitoring and performance analytics.

## 19. GitHub Repository

**Suggested Repository Description:**

AI-powered REST API using Node.js, Express.js, and Google Gemini to classify text into Complaint, Query, Feedback, and Other categories.

### Git Commands

Initialize Git:

```bash
git init
```

Add project files:

```bash
git add .
```

Commit changes:

```bash
git commit -m "feat: build AI text classification API"
```

Set the main branch:

```bash
git branch -M main
```

Connect GitHub repository:

```bash
git remote add origin <your-github-repository-url>
```

Push the project:

```bash
git push -u origin main
```

---

## 20. Conclusion

The AI-Assisted Text Classification API demonstrates how Artificial Intelligence can be integrated into a backend application to automate text analysis and classification.

Using Node.js, Express.js, and Google Gemini AI, the application provides a simple, modular, and maintainable REST API with input validation, error handling, and automated testing.

The project demonstrates practical knowledge of backend development, REST API design, third-party AI integration, and software engineering practices.
