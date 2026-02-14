# ⚠️ CLOUDINARY SETUP - REQUIRED STEPS

## YOU MUST DO THIS FIRST!

The error "Unknown API key" means you need to create an **unsigned upload preset** in Cloudinary.

## Step-by-Step Instructions:

### 1. Go to Cloudinary Dashboard

Visit: https://console.cloudinary.com/

### 2. Login

Use your Cloudinary account (Cloud Name: `fasion_tally`)

### 3. Navigate to Upload Settings

- Click the **gear icon (⚙️)** in top right corner
- Select **"Upload"** from the left menu
- OR go directly to: Settings → Upload

### 4. Create Upload Preset

- Scroll down to **"Upload presets"** section
- Click **"Add upload preset"** button

### 5. Configure the Preset

Fill in these settings:

| Setting             | Value                      |
| ------------------- | -------------------------- |
| **Preset name**     | `fashion_tally_unsigned`   |
| **Signing Mode**    | **Unsigned** ⚠️ IMPORTANT! |
| **Folder**          | `img`                      |
| **Access Mode**     | `Public`                   |
| **Unique filename** | ✅ Enabled (recommended)   |
| **Overwrite**       | ❌ Disabled (recommended)  |

### 6. Save

Click **"Save"** button at the bottom

### 7. Add Preset to Environment Variables

Add this line to your `_v1/.env.local` file:

```env
VITE_CLOUDINARY_UPLOAD_PRESET=fashion_tally_unsigned
```

### 8. Restart Dev Server

Stop your dev server (Ctrl+C) and restart:

```bash
npm run dev
```

## Current Configuration

Your `.env.local` should have:

```env
VITE_CLOUDINARY_CLOUD_NAME=fasion_tally
VITE_CLOUDINARY_API_KEY=888143985137368
VITE_CLOUDINARY_API_SECRET=gVhzzD4-daAL5yfIkYRMINbnOlA
VITE_CLOUDINARY_UPLOAD_FOLDER=img
VITE_CLOUDINARY_UPLOAD_PRESET=fashion_tally_unsigned
```

## How to Test

1. Go to signup page
2. Fill in business information (Step 3)
3. Upload a logo image
4. Click "Complete Signup"
5. Watch for "Uploading Logo..." message
6. Image uploads to Cloudinary → URL saved to Firebase ✅

## Troubleshooting

### ❌ Error: "Unknown API key" or "401 Unauthorized"

**Problem**: Upload preset not created or not set to "Unsigned"
**Solution**: Follow steps 1-6 above carefully

### ❌ Error: "Invalid upload preset"

**Problem**: Preset name doesn't match
**Solution**: Make sure the preset name in Cloudinary dashboard matches exactly: `fashion_tally_unsigned`

### ❌ Image uploads but goes to wrong folder

**Problem**: Folder not set in preset
**Solution**: Edit the preset and set Folder to `img`

### ❌ Changes not taking effect

**Problem**: Dev server not restarted
**Solution**: Stop server (Ctrl+C) and run `npm run dev` again
