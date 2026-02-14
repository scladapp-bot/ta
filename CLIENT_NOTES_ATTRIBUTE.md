# Client Notes Attribute

## Question

Is the `notes` attribute part of the client document in Firebase?

## Answer

✅ **YES** - The `notes` attribute exists in both projects and is stored in Firebase.

## Implementation Details

### In tally-main (TypeScript/Next.js)

**Schema Definition** (`components/clients/client-form.tsx`):

```typescript
const clientSchema = z.object({
  name: z.string().min(2),
  email: z.string().email(),
  phone: z.string().min(6),
  address: z.string().optional(),
  status: z.enum(["Active", "Inactive"]),
  notes: z.string().optional(), // ✅ Notes field
  // ... measurement fields
});
```

**Usage**:

- Displayed in client details page with a dedicated "Notes" tab
- Editable through the client form
- Shows "No notes available" if empty
- Can contain special requirements, preferences, or additional information

### In \_v1 (React/Vite)

**Form Data** (`pannel_pages/AddClientPanel/AddClientPanel.jsx`):

```javascript
const [formData, setFormData] = useState({
  name: "",
  email: "",
  phone: "",
  address: "",
  status: "Active",
  notes: "", // ✅ Notes field
});
```

**Saved to Firebase**:

```javascript
const clientData = {
  name: formData.name.trim(),
  email: formData.email.trim(),
  phone: formData.phone.trim(),
  address: formData.address.trim() || "",
  status: formData.status,
  notes: formData.notes.trim() || "", // ✅ Saved to Firebase
  userEmail: user.email,
  // ...
};

await setDoc(doc(db, "fashiontally_clients", tenantDocId), clientData);
```

**Display** (`pannel_pages/ClientDetailsPanel/tabs/ClientOverview.jsx`):

- Shows notes in the Overview tab
- Has an "Edit Notes" button
- Displays placeholder text if no notes exist

## Firebase Document Structure

```javascript
// fashiontally_clients collection
{
  name: "Client Name",
  email: "client@email.com",
  phone: "1234567890",
  address: "Client Address",
  status: "Active",
  notes: "Prefers Ankara fabric. Regular customer for traditional events.",  // ✅
  userEmail: "user@email.com",
  createdAt: Timestamp,
  updatedAt: Timestamp,
  // ... other fields
}
```

## Common Use Cases

The `notes` field is typically used for:

- Client preferences (fabric types, colors, styles)
- Special requirements or restrictions
- Important dates (birthdays, anniversaries)
- Communication preferences
- Payment terms or arrangements
- Any other relevant information about the client

## Field Properties

| Property   | Value                      |
| ---------- | -------------------------- |
| Field Name | `notes`                    |
| Type       | String                     |
| Required   | No (optional)              |
| Default    | Empty string `""`          |
| Max Length | No limit (Firebase string) |
| Searchable | Yes (can be queried)       |
| Editable   | Yes                        |

## UI Components

### tally-main

- **Location**: Client details page, "Notes" tab
- **Input**: Textarea with placeholder
- **Display**: Whitespace-preserved text display

### \_v1

- **Location**:
  - Add Client Panel (input)
  - Client Overview tab (display with edit button)
- **Input**: Textarea with placeholder
- **Display**: Text with edit functionality

## Status

✅ **CONFIRMED** - The `notes` attribute is a standard field in the client document across both projects and is stored in Firebase.
