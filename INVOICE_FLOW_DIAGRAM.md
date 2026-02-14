# Invoice Integration Flow Diagram

## Component Hierarchy

```
ClientsManagement (Main Container)
│
├── State Management
│   ├── showClientDetails
│   ├── showCreateInvoice
│   ├── showViewInvoice
│   ├── selectedClient
│   └── selectedInvoice
│
├── SlideInMenu (Client Details - 500px)
│   └── ClientDetailsPanel
│       ├── Props: onCreateInvoice, onViewInvoice
│       └── Invoice Tab
│           └── ClientInvoice
│               ├── Fetches invoices by client email
│               ├── Displays invoice summary
│               ├── Shows invoice list
│               └── Buttons:
│                   ├── "Create Invoice" → calls onCreateInvoice()
│                   └── Invoice item click → calls onViewInvoice(invoice)
│
├── SlideInMenu (Create Invoice - 500px)
│   └── CreateInvoicePanel
│       ├── Pre-filled with client data
│       ├── Add items, prices, discounts
│       └── Save to Firebase
│
└── SlideInMenu (View Invoice - 500px)
    └── InvoiceViewPanel
        ├── Display full invoice
        ├── Export PDF
        └── Share functionality
```

## User Flow

### Creating an Invoice

```
1. User opens Client Details
   ↓
2. User clicks "Invoice" tab
   ↓
3. User sees invoice list (or empty state)
   ↓
4. User clicks "Create Invoice" button
   ↓
5. ClientInvoice calls onCreateInvoice(client)
   ↓
6. ClientsManagement:
   - Closes Client Details panel
   - Opens Create Invoice panel
   - Pre-fills client information
   ↓
7. User fills invoice details and saves
   ↓
8. Invoice saved to Firebase
   ↓
9. Create Invoice panel closes
   ↓
10. Invoice appears in client's invoice list (real-time)
```

### Viewing an Invoice

```
1. User opens Client Details
   ↓
2. User clicks "Invoice" tab
   ↓
3. User sees list of invoices
   ↓
4. User clicks on an invoice
   ↓
5. ClientInvoice calls onViewInvoice(invoice)
   ↓
6. ClientsManagement:
   - Closes Client Details panel
   - Opens Invoice View panel
   - Passes selected invoice
   ↓
7. User views invoice details
   ↓
8. User can export PDF or share
```

## Data Flow

### Invoice Query

```javascript
// In ClientInvoice.jsx
query(
  collection(db, "fashiontally_invoices"),
  where("userEmail", "==", user.email),
  where("clientEmail", "==", client.email), // Filter by client
  orderBy("createdAt", "desc")
);
```

### Pre-filling Client Data

```javascript
// In ClientsManagement.jsx
<CreateInvoicePanel
  selectedInvoice={{
    clientName: selectedClient?.name,
    clientEmail: selectedClient?.email,
    clientPhone: selectedClient?.phone,
    clientAddress: selectedClient?.address,
  }}
  isEditMode={false}
/>
```

## Panel Navigation Pattern

This follows the same pattern as the Design integration:

1. **Close parent panel** when opening child panel
2. **Pre-fill data** from parent context
3. **Real-time updates** reflect immediately in lists
4. **Consistent width** (500px) for all panels

## Key Features

✅ Real-time invoice updates using Firebase onSnapshot
✅ Client information pre-filled when creating invoice
✅ Invoice summary (total, paid count, pending count)
✅ Status badges with color coding
✅ Empty state with call-to-action
✅ Reuses existing invoice components
✅ Consistent panel navigation flow
✅ All panels set to 500px width
