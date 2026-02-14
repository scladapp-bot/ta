# EmailJS Quick Start - 5 Minutes Setup

Get OTP emails working in 5 minutes!

## Step 1: EmailJS Account (2 minutes)

1. Go to [https://dashboard.emailjs.com/](https://dashboard.emailjs.com/)
2. Sign up (free - 200 emails/month)
3. Verify your email

## Step 2: Connect Email Service (1 minute)

1. Click **"Email Services"** → **"Add New Service"**
2. Choose **Gmail** (easiest)
3. Click **"Connect Account"** and sign in with Google
4. Copy your **Service ID** (looks like: `service_xxxxxxx`)

## Step 3: Create Template (1 minute)

1. Click **"Email Templates"** → **"Create New Template"**
2. Set **Template ID** to: `template_t454cos`
3. Paste this in the content area:

```html
<h1>FashionTally Verification</h1>
<p>Your OTP code is: <strong>{{passcode}}</strong></p>
<p>Sent at: {{time}}</p>
<p>To: {{email}}</p>
```

4. Click **"Save"**

## Step 4: Get Public Key (30 seconds)

1. Click **"Account"** (top right)
2. Copy your **Public Key**

## Step 5: Configure App (30 seconds)

Edit `_v1/.env.local`:

```env
VITE_EMAILJS_SERVICE_ID=service_xxxxxxx
VITE_EMAILJS_TEMPLATE_ID=template_t454cos
VITE_EMAILJS_PUBLIC_KEY=your_public_key_here
```

## Step 6: Test It!

```bash
cd _v1
npm run dev
```

Go to signup page and test! 🎉

## Troubleshooting

- **Email not received?** Check spam folder
- **Error in console?** Restart dev server after updating `.env.local`
- **Still not working?** See [EMAILJS_SETUP_GUIDE.md](./EMAILJS_SETUP_GUIDE.md)

## Template Variables

Your EmailJS template must use:

- `{{passcode}}` - The OTP code
- `{{time}}` - Timestamp
- `{{email}}` - Recipient email

That's it! Your OTP emails are ready to go! 📧
