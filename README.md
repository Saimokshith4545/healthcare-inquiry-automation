# AI-Powered Healthcare Inquiry Automation

## Project Overview

An AI-powered healthcare inquiry management system that automates inquiry classification, category-based responses, database storage, and administrative status tracking using n8n and Google Gemini AI.

## Key Features

- User-friendly patient inquiry submission interface
- AI-powered inquiry classification
- Automated category-based responses
- Centralized inquiry storage
- Administrative dashboard with search and filtering
- Real-time inquiry status updates
- REST API integration
- Request validation and error handling

## Technology Stack

- **Frontend:** HTML, CSS, JavaScript
- **Workflow Automation:** n8n
- **Artificial Intelligence:** Google Gemini AI
- **Database:** n8n Data Tables
- **Integration:** REST APIs, Webhooks, JSON
- **Testing:** cURL, Command Prompt

## Inquiry Categories

- Appointment Booking
- Billing
- General Information
- Medical Inquiry
- Other

## System Architecture

```mermaid
flowchart TD
    A[Patient Inquiry Interface] --> B[n8n POST Webhook]
    B --> C[Google Gemini AI Classification]
    C --> D{Category Routing}

    D --> E[Appointment Booking]
    D --> F[Billing]
    D --> G[General Information]
    D --> H[Medical Inquiry]
    D --> I[Other]

    E --> J[n8n Data Tables]
    F --> J
    G --> J
    H --> J
    I --> J

    J --> K[Return Automated Response]
    K --> A

    L[Admin Dashboard] --> M[GET Dashboard API]
    M --> J
    J --> M
    M --> L

    L --> N[POST Status Update API]
    N --> O[Request Validation]
    O -->|Valid| J
    O -->|Invalid| P[HTTP 400 Error]
    J -->|Record Not Found| Q[HTTP 404 Error]
```

Patient Interface → n8n Webhook → Gemini AI Classification → Category Routing → Automated Response → Database Storage

Admin Dashboard → REST API → Database Retrieval and Status Management

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /webhook/healthcare-inquiry | Submit an inquiry |
| GET | /webhook/healthcare-inquiries | Retrieve inquiries |
| POST | /webhook/update-inquiry-status | Update inquiry status |

## Inquiry Status Management

- Received
- In Progress
- Resolved

## Project Structure

```
healthcare-automation/
├── index.html
├── admin.html
├── README.md
└── workflows/
    ├── healthcare-inquiry-automation.json
    ├── healthcare-dashboard-api.json
    └── healthcare-status-update-api.json
```

## Local Setup

1. Install Node.js and n8n.
2. Start n8n using `n8n start`.
3. Access n8n at http://localhost:5678.
4. Create a Data Table named `healthcare_inquires` with five string columns: patient_name, inquiry, category, status, and response.
5. Import the three workflow JSON files.
6. Configure your own Google Gemini API credentials.
7. Select your local Data Table in each database node.
8. Publish all three workflows.
9. Open index.html to submit inquiries.
10. Open admin.html to manage inquiries.

## Business Benefits

- Reduces manual inquiry classification.
- Improves administrative efficiency.
- Provides consistent acknowledgment responses.
- Centralizes inquiry tracking.
- Demonstrates AI integration with low-code workflow automation.
## Project Screenshots

### 1. Patient Inquiry Interface
![Patient Interface](screenshots/patient-interface.png)

### 2. AI-Powered Automated Response
![AI Response](screenshots/ai-response.png)

### 3. Administrative Dashboard
![Admin Dashboard](screenshots/admin-dashboard.png)

### 4. n8n Workflow Automation
![Main Workflow](screenshots/n8n-main-workflow.png)

### 5. Database Records
![Database Records](screenshots/database-records.png)



## Future Enhancements

- CRM integration with Zoho CRM or GoHighLevel
- Automated email and SMS notifications
- Role-based access control
- AI classification fallback handling
- Enhanced input validation
- Analytics and reporting
- Secure cloud deployment

## Disclaimer

This project is a local educational and portfolio prototype designed exclusively for fictional data. It is not a production healthcare system, does not provide medical advice, and is not certified as HIPAA compliant. Staff follow-up and appointment scheduling are simulated. The current API endpoints do not implement authentication.

## Author

Sai Mokshith Palle

Master's in Data Science — University at Buffalo
