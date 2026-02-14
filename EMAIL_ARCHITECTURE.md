# Email Integration Architecture

## System Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                         User Browser                             │
│                                                                   │
│  ┌────────────────────────────────────────────────────────┐    │
│  │  _v1 Frontend (React + Vite)                           │    │
│  │  http://localhost:5173                                 │    │
│  │                                                         │    │
│  │  Components:                                           │    │
│  │  • Step1PersonalInfo.jsx (Signup Form)                │    │
│  │  • OTPVerificationModal.jsx (OTP Input)               │    │
│  │                                                         │    │
│  │  Utils:                                                │    │
│  │  • emailService.js (API calls)                        │    │
│  └────────────────────────────────────────────────────────┘    │
│                            │                                     │
│                            │ HTTP POST /send-otp                │
│                            ▼                                     │
└─────────────────────────────────────────────────────────────────┘
                             │
                             │
┌─────────────────────────────────────────────────────────────────┐
│                    EmailFT Service (Express)                     │
│                    http://localhost:3001                         │
│                                                                   │
│  Endpoints:                                                      │
│  • GET  /           → Health check                              │
│  • POST /send-otp   → Send OTP email                           │
│                                                                   │
│  Dependencies:                                                   │
│  • mailtrap (Email SDK)                                         │
│  • express (Web server)                                         │
│  • cors (Cross-origin requests)                                 │
└─────────────────────────────────────────────────────────────────┘
                             │
                             │ Mailtrap API
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Mailtrap Service                            │
│                      https://mailtrap.io                         │
│                                                                   │
│  • Email delivery infrastructure                                │
│  • SMTP relay                                                   │
│  • Analytics & tracking                                         │
│  • Inbox placement optimization                                 │
└─────────────────────────────────────────────────────────────────┘
                             │
                             │ SMTP
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                      User's Email Inbox                          │
│                                                                   │
│  📧 Beautiful HTML email with OTP code                          │
└─────────────────────────────────────────────────────────────────┘
```

## Data Flow

### 1. User Signup

```
User fills form → Clicks "Next" → Frontend validates
```

### 2. OTP Generation

```javascript
// Frontend: src/utils/emailService.js
const otp = generateOTP(); // "123456"
```

### 3. Email Request

```javascript
// Frontend: src/utils/emailService.js
POST http://localhost:3001/send-otp
{
  "email": "user@example.com",
  "otp": "123456",
  "name": "User Name"
}
```

### 4. Email Processing

```javascript
// Backend: EmailFT/server.js
client.send({
  from: { name: "FashionTally", email: SENDER_EMAIL },
  to: [{ email: "user@example.com" }],
  subject: "Your FashionTally Verification Code",
  html: "...", // Beautiful HTML template
});
```

### 5. Email Delivery

```
EmailFT → Mailtrap → User's Inbox
```

### 6. User Verification

```
User receives email → Enters OTP → Frontend verifies → Continues signup
```

## Configuration Files

### \_v1/.env.local

```env
# Points to EmailFT service
VITE_EMAIL_SERVICE_URL=http://localhost:3001
```

### EmailFT/.env

```env
# Mailtrap credentials
MAILTRAP_TOKEN=your-token-here
SENDER_EMAIL=your-email@example.com
```

## Key Components

### Frontend (\_v1)

**1. Email Service Utility**

```
src/utils/emailService.js
├── sendOTP()           → Send OTP via API
├── generateOTP()       → Generate 6-digit code
└── checkEmailService() → Health check
```

**2. Signup Component**

```
src/pages/NewSignup/steps/Step1PersonalInfo.jsx
├── Form validation
├── OTP generation
├── Email sending
├── Loading states
└── Error handling
```

**3. OTP Modal**

```
src/components/OTPVerificationModal/OTPVerificationModal.jsx
├── OTP input fields
├── Verification logic
└── User feedback
```

### Backend (EmailFT)

**1. Express Server**

```
EmailFT/server.js
├── CORS middleware
├── JSON body parser
├── Health check endpoint
└── Send OTP endpoint
```

**2. Email Templates**

```
server.js → HTML template
├── Header (FashionTally branding)
├── OTP display (large, styled)
├── Instructions
└── Footer
```

## Security Considerations

### Current Implementation

- ✅ CORS enabled for frontend
- ✅ Input validation (email, OTP)
- ✅ Error handling
- ✅ HTTPS ready (Mailtrap)

### Recommended Additions

- ⚠️ Rate limiting (prevent spam)
- ⚠️ OTP expiration (time-based)
- ⚠️ Attempt tracking (max retries)
- ⚠️ CAPTCHA (prevent bots)
- ⚠️ Email verification status in DB

## Deployment Architecture

### Development

```
localhost:5173 (_v1) → localhost:3001 (EmailFT) → Mailtrap
```

### Production

```
your-app.com → email-api.your-app.com → Mailtrap
```

## Monitoring Points

### 1. Frontend Metrics

- OTP request success rate
- Email sending errors
- User verification rate
- Time to verify

### 2. Backend Metrics

- API response time
- Email delivery success
- Error rates
- Request volume

### 3. Email Metrics (Mailtrap)

- Delivery rate
- Open rate
- Bounce rate
- Spam complaints

## Error Handling Flow

```
User clicks "Next"
      ↓
Generate OTP
      ↓
Try send email
      ↓
   Success? ──No──→ Show error toast
      │              Log OTP to console
      │              Keep modal open
      Yes
      ↓
Show success toast
Display OTP modal
Wait for user input
```

## Technology Stack

### Frontend

- React 18
- Vite
- React Hot Toast (notifications)
- Fetch API (HTTP requests)

### Backend

- Node.js
- Express.js
- Mailtrap SDK
- CORS middleware

### Email Service

- Mailtrap (delivery)
- HTML email templates
- Token-based auth

## File Structure

```
_v1/
├── .env.local                          # Email service URL
├── src/
│   ├── utils/
│   │   └── emailService.js            # Email API wrapper
│   ├── pages/
│   │   └── NewSignup/
│   │       └── steps/
│   │           └── Step1PersonalInfo.jsx  # Signup form
│   └── components/
│       └── OTPVerificationModal/
│           └── OTPVerificationModal.jsx   # OTP input
└── docs/
    ├── EMAIL_INTEGRATION_SETUP.md     # Detailed guide
    ├── EMAIL_QUICK_START.md           # Quick reference
    ├── EMAIL_INTEGRATION_COMPLETE.md  # Summary
    └── EMAIL_ARCHITECTURE.md          # This file

EmailFT/
├── .env                               # Mailtrap credentials
├── server.js                          # Express server
├── test-mailtrap.js                   # Simple test
└── test-email.js                      # Full OTP test
```

## API Contract

### Request

```http
POST /send-otp HTTP/1.1
Host: localhost:3001
Content-Type: application/json

{
  "email": "user@example.com",
  "otp": "123456",
  "name": "User Name"
}
```

### Success Response

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "success": true,
  "message": "OTP sent successfully",
  "response": {
    "success": true,
    "message_ids": ["..."]
  }
}
```

### Error Response

```http
HTTP/1.1 500 Internal Server Error
Content-Type: application/json

{
  "success": false,
  "error": "Failed to send OTP",
  "details": "Error message"
}
```

## Quick Commands

```bash
# Start email service
cd EmailFT && npm start

# Start frontend
cd _v1 && npm run dev

# Test email service
cd EmailFT && npm run test:simple

# Check email service health
curl http://localhost:3001

# Send test OTP
curl -X POST http://localhost:3001/send-otp \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","otp":"123456","name":"Test"}'
```

## Summary

This architecture provides:

- ✅ Reliable email delivery via Mailtrap
- ✅ Clean separation of concerns
- ✅ Easy to test and debug
- ✅ Scalable for production
- ✅ Good error handling
- ✅ Professional email templates
- ✅ Simple configuration
