# Order Client Auto-Fill Fix

## Issue

When clicking "New Order" from the client details panel, the client information was not being auto-filled in the NewOrderPanel.

## Root Cause

The `NewOrderPanel` component only populated the form when `editMode` was true. When creating a new order with pre-filled client data (`editMode` is false), the `useEffect` hook was not handling this case.

## Solution

Updated the `useEffect` hook in `NewOrderPanel.jsx` to handle three scenarios:

### 1. Edit Mode (existing functionality)

```javascript
if (editMode && initialData) {
  // Populate all order data including client info
  setClient(initialData.clientId || "");
  setClientName(initialData.clientName || "");
  setClientEmail(initialData.clientEmail || "");
  setClientPhone(initialData.clientPhone || "");
  // ... rest of order data
}
```

### 2. New Order with Client Pre-fill (NEW)

```javascript
else if (!editMode && initialData) {
  // New order with pre-filled client data
  setClient(initialData.clientId || "");
  setClientName(initialData.clientName || "");
  setClientEmail(initialData.clientEmail || "");
  setClientPhone(initialData.clientPhone || "");

  console.log("Pre-filling client data:", {
    clientId: initialData.clientId,
    clientName: initialData.clientName,
    clientEmail: initialData.clientEmail,
    clientPhone: initialData.clientPhone,
  });
}
```

### 3. Completely New Order (default)

```javascript
// No initialData - empty form
```

## How It Works

### Data Flow

1. User clicks "New Order" in ClientOrders tab
2. `handleCreateOrder` is called with client object
3. ClientsManagement opens NewOrderPanel with:
   ```javascript
   initialData={{
     clientId: selectedClient?.id,
     clientName: selectedClient?.name,
     clientEmail: selectedClient?.email,
     clientPhone: selectedClient?.phone,
   }}
   ```
4. NewOrderPanel's `useEffect` detects `!editMode && initialData`
5. Client fields are populated:
   - Client dropdown shows selected client
   - Name field shows client name
   - Email field shows client email
   - Phone field shows client phone

### Client Dropdown Behavior

The client dropdown uses the `client` state (which stores the clientId):

```javascript
<Input
  type="select"
  value={client} // Pre-filled with clientId
  options={[
    { value: "", label: "Select client" },
    ...clients.map((c) => ({
      value: c.id,
      label: `${c.name} - ${c.phone}`,
    })),
  ]}
/>
```

When the dropdown value matches a client ID, it displays that client as selected.

### Client Details Fields

The name, email, and phone fields are also pre-filled:

```javascript
<Input
  type="text"
  label="Name *"
  value={clientName}  // Pre-filled
  // ...
/>

<Input
  type="email"
  label="Email *"
  value={clientEmail}  // Pre-filled
  // ...
/>

<Input
  type="text"
  label="Phone *"
  value={clientPhone}  // Pre-filled
  // ...
/>
```

## Testing

### Test Steps

1. Open a client's details panel
2. Navigate to the Orders tab
3. Click "New Order" button
4. Verify the following are pre-filled:
   - Client dropdown shows the client's name
   - Name field shows client's name
   - Email field shows client's email
   - Phone field shows client's phone
5. Verify you can still:
   - Change the selected client
   - Edit the client details
   - Create the order successfully

### Expected Behavior

✅ Client dropdown pre-selected with correct client  
✅ Name field populated  
✅ Email field populated  
✅ Phone field populated  
✅ User can modify any field  
✅ User can select a different client from dropdown  
✅ Order saves with correct client reference

## Files Modified

- `_v1/src/pannel_pages/NewOrderPanel/NewOrderPanel.jsx`

## Related Components

- `ClientOrders.jsx` - Triggers the create order action
- `ClientDetailsPanel.jsx` - Passes the callback
- `ClientsManagement.jsx` - Manages panel state and passes initialData

## Console Logging

Added console log for debugging:

```javascript
console.log("Pre-filling client data:", {
  clientId: initialData.clientId,
  clientName: initialData.clientName,
  clientEmail: initialData.clientEmail,
  clientPhone: initialData.clientPhone,
});
```

Check browser console to verify client data is being passed correctly.

## Status

✅ **FIXED** - Client information now auto-fills when creating a new order from client details panel.
