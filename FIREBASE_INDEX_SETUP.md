# Firebase Index Setup for Client Invoices

## Issue

The client invoice query requires a composite index in Firebase to work properly. The error message indicates:

```
FirebaseError: The query requires an index.
```

## Query Details

The query filters invoices by:

1. `userEmail` (to get current user's invoices)
2. `clientEmail` (to get specific client's invoices)
3. `createdAt` (to sort by creation date, descending)

## Solution

### Option 1: Deploy Index via Firebase CLI (Recommended)

1. **Install Firebase CLI** (if not already installed):

   ```bash
   npm install -g firebase-tools
   ```

2. **Login to Firebase**:

   ```bash
   firebase login
   ```

3. **Deploy the indexes**:

   ```bash
   cd _v1
   firebase deploy --only firestore:indexes
   ```

4. **Wait for deployment** (usually takes 1-2 minutes)

### Option 2: Create Index via Firebase Console

1. **Click the link in the error message** or go to:

   - Firebase Console → Firestore Database → Indexes tab

2. **Create a composite index** with these fields:

   - Collection: `fashiontally_invoices`
   - Fields:
     - `userEmail` - Ascending
     - `clientEmail` - Ascending
     - `createdAt` - Descending

3. **Wait for index to build** (status will show "Building..." then "Enabled")

### Option 3: Use the Auto-Generated Link

The error message includes a direct link to create the index. Simply:

1. Click the link in the browser console
2. Click "Create Index" in Firebase Console
3. Wait for the index to build

## Index Configuration

The index has been added to `firestore.indexes.json`:

```json
{
  "collectionGroup": "fashiontally_invoices",
  "queryScope": "COLLECTION",
  "fields": [
    {
      "fieldPath": "userEmail",
      "order": "ASCENDING"
    },
    {
      "fieldPath": "clientEmail",
      "order": "ASCENDING"
    },
    {
      "fieldPath": "createdAt",
      "order": "DESCENDING"
    }
  ]
}
```

## Verification

After creating the index:

1. **Refresh the application**
2. **Open a client's details panel**
3. **Navigate to the Invoice tab**
4. **Verify invoices load without errors**

The console should show:

```
📄 Loaded X invoices for client: client@email.com
```

## Troubleshooting

### Index Still Not Working

- Wait a few more minutes (indexes can take time to build)
- Check Firebase Console → Indexes tab for status
- Ensure the index status shows "Enabled" (not "Building" or "Error")

### Multiple Error Messages

- The error may appear multiple times during development
- Once the index is created, all instances will resolve
- Clear browser console and refresh to verify

### Index Build Failed

- Check Firebase project permissions
- Ensure you have "Editor" or "Owner" role
- Try creating the index manually via Firebase Console

## Related Files

- `_v1/firestore.indexes.json` - Index configuration file
- `_v1/src/pannel_pages/ClientDetailsPanel/tabs/ClientInvoice.jsx` - Query implementation

## Status

⚠️ **ACTION REQUIRED**: Deploy the Firebase index using one of the methods above to resolve the error.
