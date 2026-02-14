# Email Integration - Quick Start

## Setup (2 minutes)

### 1. Configure EmailFT Service

```bash
cd EmailFT
cp .env.example .env
```

Edit `EmailFT/.env`:

```env
MAILTRAP_TOKEN=your-mailtrap-token
SENDER_EMAIL=your-email@example.com
```

Get token from: https://mailtrap.io/api-tokens

### 2. Start EmailFT Service

```bash
cd EmailFT
npm install
npm start
```

Should see:

```
🚀 Email server running on http://localhost:3001
✅ Mailtrap client is ready to send messages
```

### 3. Verify \_v1 Configuration

Check `_v1/.env.local` has:

```env
VITE_EMAIL_SERVICE_URL=http://localhost:3001
```

### 4. Start Frontend

```bash
cd _v1
npm run dev
```

## Test It!

1. Go to signup page
2. Fill in form with your real email
3. Click "Next"
4. Check your email for OTP
5. Enter OTP and continue

## That's It!

Your signup now sends real OTP emails! 📧

## Quick Commands

```bash
# Start email service
cd EmailFT && npm start

# Start frontend
cd _v1 && npm run dev

# Test email service
cd EmailFT && npm run test:simple
```

## Troubleshooting

**OTP not received?**

- Check EmailFT is running
- Check spam folder
- Look at browser console for errors

**CORS error?**

- Make sure EmailFT is running on port 3001
- Check VITE_EMAIL_SERVICE_URL in .env.local

**Need help?**

- See: `EMAIL_INTEGRATION_SETUP.md` for detailed guide
- See: `EmailFT/README.md` for email service docs
