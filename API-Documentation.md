#  API Documentation - EcoAventura


##  General Configuration

- **Base URL:** `http://localhost:8000/api`
- **Required Headers:**
  - `Accept: application/json`
  - `Content-Type: application/json` (for POST/PUT requests without files)
  - `Authorization: Bearer {TOKEN}` (for protected routes)

---

##  Authentication

### User Registration
**POST** `/register`

**Body:**
```json
{
  “name”: “Juan Perez”,
  “email”: “juan@example.com”,
  “password”: “password123”,
  “password_confirmation”: “password123”
}
```

### Login
**POST** `/login`

**Body:**
```json
{
  “email”: “juan@example.com”,
  “password”: “password123”
}
```
**Response:** Returns the `user` object and the access `token`.

### User Profile
**GET** `/me` (Protected)
Returns the information of the authenticated user.

---

##  Categories

### List Categories
**GET** `/categories`

---

##  Places

### List Places (Public)
**GET** `/places`

**Parameters (Query):**
- `category_id`: Filter by category.
- `featured`: `true`/`false` to show featured places.
- `search`: Text to search by name or description.
- `per_page`: Number of results per page (default 12).

### View Place Details
**GET** `/places/{slug}`

---

##  Partners

### My Places
**GET** `/partner/places` (Restricted - Partner Role)

### Create Place
**POST** `/partner/places` (Restricted - Partner Role)
*This request must be `multipart/form-data` if it includes images.*

**Body:**
- `name` (string)
- `category_id` (numeric)
- `short_description` (string)
- `description` (string, optional)
- `address` (string, optional)
- `images[]` (file, array of images)
- `primary_image_index` (int, index of the main image in the array)

---

##  Administrator (Admin)

### Place Management
**GET** `/admin/places` (Restricted - Admin Role)
Allows viewing all places regardless of their status.

### Approve/Reject Place
**PATCH** `/admin/places/{id}/status` (Restricted - Admin Role)

**Body:**
```json
{
  “status”: “approved” // Options: pending, approved, rejected, needs_fix
}
```

---

# Notification System 

The system allows users to request to become “partners” to manage their own places. The administrator can approve or reject these requests. Notifications are automatically generated when the status of a request changes.

## Workflow

1.  **Request**: An authenticated user submits a request.
2.  **Admin Notification**: The administrator receives a count of pending requests.
3.  **Processing**: The administrator approves or rejects the request.
4.  **User Notification**: The user receives a notification informing them whether the request was accepted or rejected.
5.  **Mark as Read**: The user marks the notification as read so it disappears from their active list.

---

## User Endpoints

### 1. Submit Partner Request
`POST /api/partner-requests`

Creates a new request. A user cannot have duplicate pending requests.

**Payload:**
```json
{
    “place_name”: “Place Name”,
    “place_address”: “Place Address”
}
```

**Business Rules:**
- If the user has 3 rejected requests, they must wait 30 days to submit a new one.

---

### 2. Get Notifications
`GET /api/notifications`

Returns relevant notifications based on the user's role.

**Response for Regular User:**
Lists processed requests (approved/rejected) that have not yet been read.
```json
{
    “type”: “user”,
    “notifications”: [
        {
            “id”: 1,
            “status”: ‘approved’, // or “rejected”
            “place_name”: “Eco Hotel”,
            “user_read”: false,
            “updated_at”: “2024-02-16T...”
        }
    ]
}
```

**Response for Administrator:**
Displays the count of requests pending review.
```json
{
    “type”: “admin”,
    “count”: 5
}
```

---

### 3. Mark as Read
`PATCH /api/notifications/{id}/read`

Changes the status of a notification to “read”.

**Response:**
```json
{
    “message”: “Marked as read”
}
```

---

## Admin Endpoints

### 1. List All Requests
`GET /api/admin/partner-requests`

**Access:** Admin only.

---

### 2. Approve Request
`PATCH /api/admin/partner-requests/{id}/approve`

**Effects:**
- Changes the user's role to `partner`.
- Creates a draft of the place in the `places` table.
- Marks the request as `approved`.

---

### 3. Reject Request
`PATCH /api/admin/partner-requests/{id}/reject`

**Effects:**
- Marks the request as `rejected`.
- The user will be able to view the reason (status) in their notifications endpoint.

---

# EcoAventura Virtual Assistant (Gemini AI)

The chatbot acts as an expert tour guide for each location (destination) registered on the platform. It uses the Gemini API to generate dynamic responses based on site-specific information, including its description, location, difficulty, and reviews from other users.

## Technical Integration

- **AI Engine**: Google Gemini (`gemini-flash-latest`).
- **Authentication**: Requires a `GEMINI_API_KEY` configured in the `.env` file.
- **Context**: The system automatically injects location data and recent reviews so the AI can respond accurately.

---

## Endpoints

### 1. Message to the Chatbot
`POST /api/places/{id}/chat`

Sends a question or comment to the virtual assistant for a specific place.

**URL Parameters:**
- `id`: The ID of the place you want to ask about.

**Payload:**
```json
{
    “message”: “What is the best time to visit this place?”
}
```

**Successful Response:**
```json
{
    “response”: “The best time to visit Nevado del Ruiz is between December and March...”
}
```

---

## Bot Behavior and Rules

The chatbot is configured with strict instructions to ensure service quality:

1.  **Specific Focus**: It only answers questions about the requested place. It will not answer general questions or questions about distant locations.
2.  **Reliable Source**: Prioritizes internal data (location, coordinates, difficulty, duration).
3.  **Honesty**: If the chatbot lacks sufficient information or does not know the answer, it will include the phrase: *“If you need more specific information, contact a local guide.”*
4.  **Language**: Always responds in Spanish.
5.  **Personality**: Friendly, thorough, and professional.

---

## Context Structure (Prompt)

To generate the response, the backend constructs a message (prompt) that includes:
- Name and description of the location.
- Exact location and coordinates.
- Technical attributes: difficulty, duration, best season.
- Destination category.
- Summary of the latest user reviews (name, comment, and rating).

---

## Common Assistant Errors

- `500 API Key not configured`: The Gemini API key is missing from the backend.
- `502 Error communicating with AI service`: Connection issue or quota limit with Google.
- `404 Not Found`: The location ID does not exist.

---


## Common Response Codes
- `200 OK`: Request successful.
- `201 Created`: Resource successfully created.
- `401 Unauthorized`: Missing or invalid token.
- `403 Forbidden`: You do not have permission to perform this action.
- `422 Unprocessable Entity`: Validation error (missing or incorrect fields).
- `404 Not Found`: The resource does not exist.




