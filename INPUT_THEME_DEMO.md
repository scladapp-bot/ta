# Input Component Theme Integration Demo

## 🎨 Themed Input Component Usage

The Input component now fully supports the global theme system. Here are examples of how to use it:

## Basic Usage Examples

### 1. Text Input with Theme

```jsx
import Input from "../components/Input/Input";
import { useTheme } from "../contexts/ThemeContext";

function MyForm() {
  const { isDark } = useTheme();

  return (
    <div>
      <Input
        type="text"
        label="Full Name"
        placeholder="Enter your name"
        variant="rounded" // or "bottom"
      />

      <Input
        type="email"
        label="Email Address"
        placeholder="your@email.com"
        variant="bottom"
      />
    </div>
  );
}
```

### 2. Password Input with Theme

```jsx
<Input
  type="password"
  label="Password"
  placeholder="Enter password"
  variant="rounded"
  showPasswordToggle={true}
/>
```

### 3. Date Input with Theme

```jsx
<Input type="date" label="Birth Date" variant="rounded" />
```

### 4. Select Dropdown with Theme

```jsx
<Input
  type="select"
  label="Country"
  placeholder="Select country"
  variant="rounded"
  options={[
    { value: "us", label: "United States" },
    { value: "ca", label: "Canada" },
    { value: "uk", label: "United Kingdom" },
  ]}
/>
```

### 5. Checkbox with Theme

```jsx
<Input
  type="checkbox"
  label="I agree to the terms and conditions"
  checked={agreed}
  onChange={(e) => setAgreed(e.target.checked)}
/>
```

### 6. Switch Toggle with Theme

```jsx
<Input
  type="switch"
  label="Enable notifications"
  checked={notifications}
  onChange={(e) => setNotifications(e.target.checked)}
/>
```

### 7. Image Upload with Theme

```jsx
<Input
  type="image"
  label="Profile Picture"
  placeholder="Click to upload image"
  variant="rounded"
  accept="image/*"
  onChange={(e) => setImage(e.target.files[0])}
/>
```

### 8. Textarea with Theme

```jsx
<Input
  type="textarea"
  label="Description"
  placeholder="Enter description..."
  variant="rounded"
  rows={4}
/>
```

## Theme-Aware Features

### 1. Automatic Color Adaptation

- **Light Theme**: Clean white backgrounds with subtle borders
- **Dark Theme**: Dark backgrounds with lighter borders
- **System Theme**: Follows OS preference automatically

### 2. Interactive States

- **Hover**: Subtle background color changes
- **Focus**: Primary color borders and shadows
- **Active**: Selected background colors
- **Error**: Red borders and backgrounds
- **Disabled**: Muted colors and reduced opacity

### 3. Enhanced Accessibility

- **Focus Indicators**: Clear outline for keyboard navigation
- **Color Contrast**: Proper contrast ratios in both themes
- **Screen Reader Support**: Proper ARIA labels and descriptions

## Advanced Usage

### 1. Form with Mixed Input Types

```jsx
import { useState } from "react";
import { useTheme } from "../contexts/ThemeContext";
import Input from "../components/Input/Input";

function ProfileForm() {
  const { theme, changeTheme } = useTheme();
  const [formData, setFormData] = useState({
    name: "",
    email: "",
    password: "",
    birthDate: "",
    country: "",
    notifications: false,
    newsletter: false,
    bio: "",
    avatar: null,
  });

  const handleInputChange = (field) => (e) => {
    const value =
      e.target.type === "checkbox" ? e.target.checked : e.target.value;
    setFormData((prev) => ({ ...prev, [field]: value }));
  };

  return (
    <div className="profile-form">
      {/* Theme Toggle */}
      <div className="theme-controls">
        <button onClick={() => changeTheme("light")}>Light</button>
        <button onClick={() => changeTheme("dark")}>Dark</button>
        <button onClick={() => changeTheme("system")}>System</button>
        <span>Current: {theme}</span>
      </div>

      {/* Form Fields */}
      <Input
        type="text"
        label="Full Name"
        placeholder="Enter your name"
        variant="rounded"
        value={formData.name}
        onChange={handleInputChange("name")}
      />

      <Input
        type="email"
        label="Email"
        placeholder="your@email.com"
        variant="rounded"
        value={formData.email}
        onChange={handleInputChange("email")}
      />

      <Input
        type="password"
        label="Password"
        placeholder="Enter password"
        variant="rounded"
        value={formData.password}
        onChange={handleInputChange("password")}
      />

      <Input
        type="date"
        label="Birth Date"
        variant="rounded"
        value={formData.birthDate}
        onChange={handleInputChange("birthDate")}
      />

      <Input
        type="select"
        label="Country"
        placeholder="Select country"
        variant="rounded"
        value={formData.country}
        onChange={handleInputChange("country")}
        options={[
          { value: "us", label: "United States" },
          { value: "ca", label: "Canada" },
          { value: "uk", label: "United Kingdom" },
        ]}
      />

      <Input
        type="switch"
        label="Enable notifications"
        checked={formData.notifications}
        onChange={handleInputChange("notifications")}
      />

      <Input
        type="checkbox"
        label="Subscribe to newsletter"
        checked={formData.newsletter}
        onChange={handleInputChange("newsletter")}
      />

      <Input
        type="textarea"
        label="Bio"
        placeholder="Tell us about yourself..."
        variant="rounded"
        value={formData.bio}
        onChange={handleInputChange("bio")}
      />

      <Input
        type="image"
        label="Profile Picture"
        placeholder="Click to upload image"
        variant="rounded"
        accept="image/*"
        value={formData.avatar}
        onChange={handleInputChange("avatar")}
      />
    </div>
  );
}
```

### 2. Custom Styling with Theme Variables

```css
/* Custom input styling using theme variables */
.custom-input {
  background: var(--bg-card);
  border: 2px solid var(--border-primary);
  color: var(--text-primary);
  border-radius: 8px;
  padding: 12px 16px;
  transition: all 0.3s ease;
}

.custom-input:focus {
  border-color: var(--primary-color);
  box-shadow: 0 0 0 3px var(--primary-light);
}

.custom-input::placeholder {
  color: var(--text-tertiary);
}
```

## Theme Variables Used

The Input component uses these global theme variables:

### Colors

- `--bg-card`: Input background
- `--bg-secondary`: Image upload area background
- `--bg-tertiary`: Disabled input background
- `--text-primary`: Main text color
- `--text-secondary`: Secondary text color
- `--text-tertiary`: Placeholder text color
- `--text-inverse`: White text for dark backgrounds

### Interactive States

- `--hover-bg`: Hover background color
- `--selected-bg`: Selected/active background
- `--primary-color`: Focus and active border color
- `--primary-light`: Focus shadow color
- `--border-primary`: Default border color

### Status Colors

- `--error-color`: Error state color
- `--success-color`: Success state color
- `--warning-color`: Warning state color
- `--info-color`: Info state color

### Effects

- `--shadow-sm`: Small shadow for elements
- `--shadow-md`: Medium shadow for previews
- `--bg-overlay`: Semi-transparent overlay

## Best Practices

1. **Always use variants**: Choose between "rounded" or "bottom" variants
2. **Provide labels**: Always include labels for accessibility
3. **Handle errors**: Use the error prop for validation feedback
4. **Test both themes**: Ensure your forms work in light and dark modes
5. **Use semantic types**: Choose the correct input type for better UX

The Input component now seamlessly integrates with your app's theme system! 🎉
