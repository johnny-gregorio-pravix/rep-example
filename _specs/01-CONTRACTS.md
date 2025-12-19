# DATA CONTRACT & REQUIREMENTS

## 1. Domain: Leads (Main Entity)

### 1.1 Validation Schema (Zod / Backend)
```typescript
const LeadSchema = z.object({
  fullName: z.string().min(3, "Minimum 3 characters").max(50).trim(),
  email: z.string().email("Invalid email").toLowerCase(),
  interest: z.enum(['product', 'service', 'other'], {
    errorMap: () => ({ message: "Select a valid interest" })
  }),
  message: z.string().max(500, "Maximum 500 characters").optional()
});
```

## 2. API Contract
- **Endpoint**: POST /api/leads
- **Content-Type**: application/json

- **Success Response (201)**:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "timestamp": "ISO-Date"
  }
}
```

- **Error Response (400)**:
```json
{
  "success": false,
  "error": "Validation Failed",
  "details": [
    {
      "field": "email",
      "message": "..."
    }
  ]
}
```

## 3. Functional Requirements
- **REQ-01:** WHEN a POST request is made to `/api/leads` with valid data, THEN the system SHALL store the lead and return a 201 response with lead ID and timestamp.
- **REQ-02:** WHEN a POST request is made to `/api/leads` with invalid data, THEN the system SHALL return a 400 response with detailed validation errors.
- **REQ-03:** WHEN a lead is successfully created, THEN the system SHALL log the event with lead ID and timestamp.

## 4. UI/UX Requirements
- **REQ-UX-01:** WHEN the user clicks the "Submit" button, THE SYSTEM SHALL disable the button and show a "Loading..." state.
- **REQ-UX-02:** WHEN the API returns a validation error, THE SYSTEM SHALL display the error message directly below the specific input field using `--status-error`.
- **REQ-UX-03:** WHEN the API returns success, THE SYSTEM SHALL replace the form with a success card containing a checkmark icon and a "Thank you" message.
- **REQ-UX-04:** WHEN the viewport is mobile (< 640px), THE SYSTEM SHALL adjust the container padding to 16px.
