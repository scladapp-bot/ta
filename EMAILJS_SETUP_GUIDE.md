# EmailJS Setup Guide for FashionTally

This guide will help you set up EmailJS to send OTP emails in the \_v1 application.

## What is EmailJS?

EmailJS allows you to send emails directly from your frontend application without needing a backend server. It's perfect for sending OTP verification emails during user signup.

## Step 1: Create EmailJS Account

1. Go to [EmailJS Dashboard](https://dashboard.emailjs.com/)
2. Sign up for a free account (allows 200 emails/month)
3. Verify your email address

## Step 2: Add Email Service

1. In the EmailJS dashboard, click on **"Email Services"**
2. Click **"Add New Service"**
3. Choose your email provider:
   - **Gmail** (recommended for testing)
   - Outlook
   - Yahoo
   - Or any custom SMTP
4. Follow the connection instructions for your provider
5. Click **"Create Service"**
6. Copy the **Service ID** (you'll need this later)

### Gmail Setup (Recommended)

If using Gmail:

1. Select Gmail as your service
2. Click "Connect Account"
3. Sign in with your Google account
4. Allow EmailJS to send emails on your behalf
5. Done! Your Service ID will be shown

## Step 3: Create Email Template

1. In the EmailJS dashboard, click on **"Email Templates"**
2. Click **"Create New Template"**
3. Use this template structure:

### Template Configuration

**Template Name:** FashionTally OTP Verification

**Template ID:** `template_t454cos` (or create your own)

**Subject:** Your FashionTally Verification Code

**Content (HTML):**

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <style>
      body {
        font-family: Arial, sans-serif;
        background-color: #f5f5f5;
        margin: 0;
        padding: 20px;
      }
      .container {
        max-width: 600px;
        margin: 0 auto;
        background-color: #ffffff;
        border-radius: 8px;
        overflow: hidden;
        box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
      }
      .header {
        background-color: #16988d;
        padding: 30px;
        text-align: center;
      }
      .header h1 {
        color: #ffffff;
        margin: 0;
        font-size: 28px;
      }
      .content {
        padding: 40px 30px;
      }
      .content h2 {
        color: #16988d;
        margin: 0 0 20px 0;
        font-size: 24px;
      }
      .content p {
        color: #333333;
        font-size: 16px;
        line-height: 1.5;
        margin: 0 0 20px 0;
      }
      .otp-box {
        background: linear-gradient(135deg, #f0fffe 0%, #e6fffd 100%);
        padding: 25px;
        border-radius: 12px;
        border: 2px solid #16988d;
        text-align: center;
        margin: 20px 0;
      }
      .otp-code {
        font-size: 36px;
        font-weight: bold;
        letter-spacing: 8px;
        color: #16988d;
        font-family: "Courier New", monospace;
      }
      .footer {
        background-color: #f9f9f9;
        padding: 20px 30px;
        border-top: 1px solid #e5e7eb;
        text-align: center;
      }
      .footer p {
        color: #999999;
        font-size: 12px;
        line-height: 1.5;
        margin: 10px 0 0 0;
      }
      .info {
        color: #666666;
        font-size: 14px;
      }
    </style>
  </head>
  <body>
    <div class="container">
      <div class="header">
        <h1>FashionTally</h1>
      </div>

      <div class="content">
        <h2>Email Verification</h2>
        <p>Hello,</p>
        <p>Your verification code is:</p>

        <div class="otp-box">
          <span class="otp-code">{{passcode}}</span>
        </div>

        <p class="info">
          This code was requested at: <strong>{{time}}</strong>
        </p>
        <p class="info">
          This code will expire in <strong>10 minutes</strong>.
        </p>
        <p class="info">
          If you didn't request this code, please ignore this email.
        </p>
      </div>

      <div class="footer">
        <p>© 2024 FashionTally. All rights reserved.</p>
        <p>This is an automated message, please do not reply.</p>
        <p>Sent to: {{email}}</p>
      </div>
    </div>
  </body>
</html>
```

### Template Variables

Make sure your template uses these exact variable names:

- `{{passcode}}` - The OTP code
- `{{time}}` - Timestamp when the OTP was sent
- `{{email}}` - Recipient's email address

4. Click **"Save"**
5. Copy the **Template ID**

## Step 4: Get Your Public Key

1. In the EmailJS dashboard, click on **"Account"** (top right)
2. Go to **"General"** tab
3. Find your **Public Key** (also called API Key)
4. Copy it

## Step 5: Configure Environment Variables

Open `_v1/.env.local` and update these values:

```env
# EmailJS Configuration
VITE_EMAILJS_SERVICE_ID=service_xxxxxxx
VITE_EMAILJS_TEMPLATE_ID=template_t454cos
VITE_EMAILJS_PUBLIC_KEY=your_public_key_here
```

Replace:

- `service_xxxxxxx` with your Service ID from Step 2
- `template_t454cos` with your Template ID from Step 3 (or keep it if you used the same ID)
- `your_public_key_here` with your Public Key from Step 4

## Step 6: Test the Integration

1. Start your development server:

```bash
cd _v1
npm run dev
```

2. Go to the signup page
3. Fill in the form with your email
4. Click "Next" to trigger OTP sending
5. Check your email inbox for the OTP

## Troubleshooting

### Email not received?

1. **Check spam folder** - EmailJS emails might go to spam initially
2. **Verify email service** - Make sure your email service is connected in EmailJS dashboard
3. **Check console** - Look for error messages in browser console
4. **Verify credentials** - Double-check your Service ID, Template ID, and Public Key
5. **Check EmailJS dashboard** - Go to "Email History" to see if the email was sent

### "EmailJS is not configured" error?

- Make sure all three environment variables are set in `.env.local`
- Restart your development server after updating `.env.local`
- Check for typos in variable names (they must start with `VITE_`)

### Template variables not showing?

- Make sure your template uses `{{passcode}}`, `{{time}}`, and `{{email}}`
- Variable names are case-sensitive
- No spaces inside the curly braces

### Rate limit exceeded?

- Free plan allows 200 emails/month
- Upgrade to a paid plan for more emails
- Or use multiple EmailJS accounts for testing

## Email Template Parameters

The `emailService.js` sends these parameters to your template:

```javascript
{
  passcode: "123456",           // 6-digit OTP code
  time: "2/13/2026, 10:30:45 AM", // Current timestamp
  email: "user@example.com"     // Recipient email
}
```

Make sure your EmailJS template uses these exact variable names.

## Security Notes

1. **Public Key is safe** - It's designed to be used in frontend code
2. **Service ID is safe** - It's meant to be public
3. **Template ID is safe** - It's just an identifier
4. **Never expose** - Your EmailJS account password or private keys

## Free Plan Limits

- 200 emails per month
- 2 email services
- 2 email templates
- Email history for 30 days

Perfect for development and small projects!

## Production Considerations

For production:

1. Consider upgrading to a paid plan for higher limits
2. Set up a custom domain for better deliverability
3. Monitor your email usage in the EmailJS dashboard
4. Add rate limiting to prevent abuse
5. Consider using environment-specific templates

## Additional Resources

- [EmailJS Documentation](https://www.emailjs.com/docs/)
- [EmailJS Dashboard](https://dashboard.emailjs.com/)
- [EmailJS Pricing](https://www.emailjs.com/pricing/)
- [EmailJS Support](https://www.emailjs.com/docs/faq/)

## Need Help?

If you encounter issues:

1. Check the browser console for errors
2. Review the EmailJS dashboard for failed sends
3. Verify all configuration values
4. Test with a simple template first
5. Check EmailJS documentation

---

**Setup Complete!** 🎉

Your FashionTally application is now configured to send OTP emails using EmailJS.
