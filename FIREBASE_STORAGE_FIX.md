# Firebase Storage CORS Error Fix

## Problem

Getting CORS error when uploading images to Firebase Storage from localhost:5174

## Root Causes

1. **CORS Configuration**: Firebase Storage needs to allow localhost:5174
2. **Storage Rules**: Rules were checking email instead of uid

## Solutions Applied

### 1. Updated CORS Configuration (\_v1/cors.json)

Added `localhost:5174` and `127.0.0.1:5174` to allowed origins.

### 2. Fixed Storage Rules (\_v1/storage.rules)

Changed from checking `request.auth.token.email == userId` to `request.auth.uid == userId`

## Steps to Apply the Fix

### Option 1: Using Google Cloud CLI (Recommended)

1. **Install Google Cloud CLI**

   - Download from: https://cloud.google.com/sdk/docs/install
   - Run installer and restart terminal

2. **Authenticate**

   ```bash
   gcloud auth login
   gcloud config set project fashiontallycloud
   ```

3. **Apply CORS Configuration**

   ```bash
   cd _v1
   gsutil cors set cors.json gs://fashiontallycloud.firebasestorage.app
   ```

4. **Verify CORS**

   ```bash
   gsutil cors get gs://fashiontallycloud.firebasestorage.app
   ```

5. **Deploy Storage Rules**
   ```bash
   firebase deploy --only storage
   ```

### Option 2: Using Firebase Console

1. **Update CORS via Firebase Console**

   - Go to https://console.cloud.google.com/storage/browser
   - Select your bucket: `fashiontallycloud.firebasestorage.app`
   - Click "Permissions" tab
   - Click "CORS" tab
   - Add the CORS configuration from `cors.json`

2. **Update Storage Rules**
   - Go to https://console.firebase.google.com/
   - Select project: `fashiontallycloud`
   - Go to Storage → Rules
   - Copy content from `storage.rules` and publish

### Option 3: Quick Development Fix

If you can't apply CORS immediately, use this workaround:

1. **Change your dev server port to 5173**
   In `_v1/vite.config.js`:

   ```javascript
   export default defineConfig({
     server: {
       port: 5173, // Change from 5174 to 5173
     },
   });
   ```

2. **Or use Cloudinary instead**
   The project already has Cloudinary setup. Check `_v1/src/utils/cloudinaryUpload.js`

## Testing After Fix

1. Clear browser cache (Ctrl+Shift+Delete)
2. Restart dev server
3. Try uploading a brand logo
4. Check browser console - should see no CORS errors

## Additional Notes

- CORS changes can take 5-10 minutes to propagate
- If still having issues, try incognito mode
- Make sure you're logged in to Firebase in your app
- Check Firebase Console for any service outages

## Production Deployment

Before deploying to production:

1. Update CORS origins to include your production domain
2. Review and tighten storage rules for security
3. Consider using signed URLs for sensitive uploads
4. Implement proper error handling

## Troubleshooting

**Still getting CORS errors?**

- Verify Firebase project ID is correct
- Check that you're authenticated (user.uid exists)
- Try using a different browser
- Check Firebase Console → Storage → Usage for any quota issues
- Verify storage bucket name matches your Firebase config

**Upload fails silently?**

- Check browser console for detailed error messages
- Verify file size is within limits (default 5MB)
- Check file type is allowed
- Ensure user is authenticated before upload
