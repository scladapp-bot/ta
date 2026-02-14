# Complete Admin Deletion Guide

## Current Limitation

The current client-side implementation can only delete the Firestore document but **cannot delete Firebase Auth users** due to security restrictions. This means:

- ✅ **Firestore Document**: Deleted (admin loses all app permissions)
- ❌ **Firebase Auth User**: Still exists (email remains in Firebase Auth)

## Why This Happens

Firebase Auth user deletion requires **server-side Firebase Admin SDK** for security reasons. Client-side code cannot delete other users' accounts.

## Solutions

### Option 1: Server-Side Deletion (Recommended)

Create a server-side endpoint that uses Firebase Admin SDK to delete both Firestore document and Auth user.

#### Backend Implementation (Node.js/Express example):

```javascript
// server/routes/admin.js
const admin = require("firebase-admin");
const express = require("express");
const router = express.Router();

// Initialize Firebase Admin SDK
const serviceAccount = require("../path/to/serviceAccountKey.json");
admin.initializeApp({
  credential: admin.credential.cert(serviceAccount),
});

const auth = admin.auth();
const firestore = admin.firestore();

// DELETE /api/admin/delete-user
router.delete("/delete-user", async (req, res) => {
  try {
    const { email, requestingUserEmail } = req.body;

    // Verify requesting user is authorized (main account owner)
    const requestingUser = await firestore
      .collection("fashiontally_users")
      .doc(requestingUserEmail)
      .get();

    if (!requestingUser.exists || requestingUser.data().role !== "main_owner") {
      return res.status(403).json({ error: "Unauthorized" });
    }

    // Get admin to delete
    const adminDoc = await firestore
      .collection("fashiontally_admins")
      .doc(email)
      .get();

    if (!adminDoc.exists) {
      return res.status(404).json({ error: "Admin not found" });
    }

    const adminData = adminDoc.data();

    // Verify the admin was invited by the requesting user
    if (adminData.invitedBy !== requestingUserEmail) {
      return res
        .status(403)
        .json({ error: "Can only delete admins you created" });
    }

    // Delete from Firebase Auth
    await auth.deleteUser(adminData.uid);
    console.log("✅ Firebase Auth user deleted:", adminData.uid);

    // Delete from Firestore
    await firestore.collection("fashiontally_admins").doc(email).delete();
    console.log("✅ Firestore document deleted:", email);

    res.json({
      success: true,
      message: "Admin completely deleted from both Auth and Firestore",
      deletedAdmin: adminData,
    });
  } catch (error) {
    console.error("❌ Delete admin error:", error);
    res.status(500).json({ error: error.message });
  }
});

module.exports = router;
```

#### Frontend Integration:

```javascript
// In use-admin-management.jsx
const deleteAdminComplete = async (adminEmail) => {
  try {
    const response = await fetch("/api/admin/delete-user", {
      method: "DELETE",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        email: adminEmail,
        requestingUserEmail: user.email,
      }),
    });

    const result = await response.json();

    if (result.success) {
      // Update local state
      setAdmins((prev) => prev.filter((a) => a.email !== adminEmail));
      return {
        success: true,
        message: `Admin "${result.deletedAdmin.name}" has been completely deleted from both Firebase Auth and Firestore.`,
        completelyDeleted: true,
      };
    } else {
      throw new Error(result.error);
    }
  } catch (error) {
    throw new Error(`Server-side deletion failed: ${error.message}`);
  }
};
```

### Option 2: Disable User Instead of Delete

Instead of deleting, disable the user account:

```javascript
// In use-admin-management.jsx
const disableAdmin = async (adminEmail) => {
  try {
    // Update Firestore to mark as disabled
    const adminRef = doc(db, "fashiontally_admins", adminEmail);
    await updateDoc(adminRef, {
      status: "disabled",
      disabledAt: new Date().toISOString(),
      disabledBy: user.email,
    });

    // Update local state
    setAdmins((prev) =>
      prev.map((a) =>
        a.email === adminEmail ? { ...a, status: "disabled" } : a
      )
    );

    return {
      success: true,
      message:
        "Admin account has been disabled. They can no longer access the system.",
      disabled: true,
    };
  } catch (error) {
    throw error;
  }
};
```

### Option 3: Hybrid Approach

Combine both approaches - try server-side deletion first, fall back to disable:

```javascript
const deleteOrDisableAdmin = async (adminEmail) => {
  try {
    // Try server-side complete deletion first
    return await deleteAdminComplete(adminEmail);
  } catch (serverError) {
    console.warn(
      "Server-side deletion failed, falling back to disable:",
      serverError
    );

    // Fall back to disabling the admin
    return await disableAdmin(adminEmail);
  }
};
```

## Implementation Steps

### For Complete Solution (Server-Side):

1. **Set up Firebase Admin SDK** on your backend
2. **Create the delete endpoint** with proper authentication
3. **Update the frontend** to call the server endpoint
4. **Add error handling** for network issues
5. **Test thoroughly** with proper authorization checks

### For Quick Fix (Disable Only):

1. **Update the deleteAdmin function** to disable instead of delete
2. **Modify the UI** to show disabled admins differently
3. **Add re-enable functionality** if needed

## Security Considerations

- ✅ **Verify requesting user** is authorized to delete the admin
- ✅ **Check admin ownership** (can only delete admins you created)
- ✅ **Use proper authentication** for server endpoints
- ✅ **Log all deletion attempts** for audit purposes
- ✅ **Rate limit deletion requests** to prevent abuse

## Current Status

The current implementation:

- ✅ **Removes admin from your team** (they lose all access)
- ✅ **Deletes Firestore permissions** (cannot access app features)
- ⚠️ **Leaves Firebase Auth user** (email remains in Firebase Auth)
- ✅ **Provides clear user feedback** about the limitation

This is **functionally sufficient** for most use cases since the admin loses all access to your application, but for complete cleanup, server-side deletion is recommended.
