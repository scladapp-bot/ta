# Email Integration Setup Guide

The \_v1 frontend has been configured to send OTP emails via the EmailFT service.

## Configuration

### Environment Variables

Added to `.env.local`:

```env
# Email Service Configuration
VITE_EMAIL_SERVICE_URL=http://localhost:3001
```

This variable points to your EmailFT service. Update it for production deployment.

## Files Modified

### 1. `.env.local`

- Added `VITE_EMAIL_SERVICE_URL` variable

### 2. `src/utils/emailService.js` (NEW)

Created a reusable email service utility with:

- `sendOTP()` - Send OTP to user's email
- `generateOTP()` - Generate random 6-digit OTP
- `checkEmailService()` - Health check for email service

### 3. `src/pages/NewSignup/steps/Step1PersonalInfo.jsx`

Updated to:

- Import email service utilities
- Send OTP via EmailFT service when user clicks "Next"
- Show loading state while sending email
- Display success/error messages
- Fallback to console logging if email service fails

## How It Works

1. User fills in name, email, and phone on signup form
2. User clicks "Next" button
3. System generates a 6-digit OTP
4. OTP is sent to user's email via EmailFT service
5. OTP modal appears for user to enter the code
6. User enters OTP and proceeds to next step

## Testing

### Prerequisites

1. Make sure EmailFT service is running:

   ```bash
   cd EmailFT
   npm start
   ```

2. EmailFT should be configured with Mailtrap credentials in `EmailFT/.env`:
   ```env
   MAILTRAP_TOKEN=your-token-here
   SENDER_EMAIL=your-email@example.com
   ```

### Test the Integration

1. Start the \_v1 frontend:

   ```bash
   cd _v1
   npm run dev
   ```

2. Navigate to the signup page

3. Fill in the form with:

   - Name: Test User
   - Email: your-email@example.com (use your real email)
   - Phone: 1234567890

4. Click "Next"

5. Check:

   - Toast notification: "OTP sent to your email!"
   - Console log: "✅ OTP sent successfully"
   - Your email inbox for the OTP

6. Enter the OTP from your email

7. Verify it works!

## Error Handling

The integration includes robust error handling:

- **Email service unavailable**: Shows error toast, logs OTP to console as fallback
- **Network error**: Shows error toast, logs OTP to console
- **Invalid response**: Shows error toast with details

## Production Deployment

For production, update the environment variable:

```env
# Production
VITE_EMAIL_SERVICE_URL=https://your-email-service.com

# Staging
VITE_EMAIL_SERVICE_URL=https://staging-email-service.com

# Development
VITE_EMAIL_SERVICE_URL=http://localhost:3001
```

## Email Service API

The EmailFT service exposes these endpoints:

### Health Check

```
GET /
Response: { status: "ok", message: "...", timestamp: "..." }
```

### Send OTP

```
POST /send-otp
Body: {
  "email": "user@example.com",
  "otp": "123456",
  "name": "User Name"
}
Response: {
  "success": true,
  "message": "OTP sent successfully",
  "response": { ... }
}
```

## Utility Functions

### sendOTP()

```javascript
import { sendOTP } from "../utils/emailService";

const result = await sendOTP({
  email: "user@example.com",
  otp: "123456",
  name: "User Name",
});

if (result.success) {
  console.log("Email sent!");
} else {
  console.error("Error:", result.error);
}
```

### generateOTP()

```javascript
import { generateOTP } from "../utils/emailService";

const otp = generateOTP(); // Returns "123456"
```

### checkEmailService()

```javascript
import { checkEmailService } from "../utils/emailService";

const isAvailable = await checkEmailService();
if (isAvailable) {
  console.log("Email service is ready");
}
```

## Troubleshooting

### OTP not received

1. Check EmailFT service is running:

   ```bash
   curl http://localhost:3001
   ```

2. Check browser console for errors

3. Verify Mailtrap configuration in EmailFT

4. Check spam/junk folder

### CORS errors

Make sure EmailFT has CORS enabled (it should by default):

```javascript
app.use(cors());
```

### Environment variable not working

1. Restart the dev server after changing `.env.local`
2. Verify the variable name starts with `VITE_`
3. Check the variable is being read:
   ```javascript
   console.log(import.meta.env.VITE_EMAIL_SERVICE_URL);
   ```

## Next Steps

- Add rate limiting to prevent OTP spam
- Implement OTP expiration (currently 10 minutes in email text)
- Add resend OTP functionality
- Store OTP attempts in database
- Add email verification status to user profile

## Support

- EmailFT Documentation: `EmailFT/README.md`
- Mailtrap Docs: https://mailtrap.io/docs
- Email Service Utility: `src/utils/emailService.js`
