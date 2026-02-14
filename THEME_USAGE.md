# Global Theme System Usage Guide

## 🎨 How to Use the Global Theme System

The global theme system is now set up and ready to use across your entire app. Here's how to implement it in different pages and components:

## 1. Using Theme Context Hook

### Import and Use the Hook

```jsx
import { useTheme } from "../contexts/ThemeContext";

function MyComponent() {
  const {
    theme, // Current theme: 'light', 'dark', or 'system'
    actualTheme, // Resolved theme: 'light' or 'dark'
    changeTheme, // Function to change theme
    getCurrentTheme, // Function to get current resolved theme
    isLight, // Boolean: true if current theme is light
    isDark, // Boolean: true if current theme is dark
    isSystem, // Boolean: true if system theme is selected
  } = useTheme();

  return (
    <div>
      <p>Current theme: {actualTheme}</p>
      <button onClick={() => changeTheme("dark")}>Switch to Dark</button>
      <button onClick={() => changeTheme("light")}>Switch to Light</button>
      <button onClick={() => changeTheme("system")}>Use System</button>
    </div>
  );
}
```

## 2. Using CSS Variables in Your Stylesheets

### Method 1: Use Pre-defined CSS Variables

```css
/* Your component CSS file */
.my-component {
  background-color: var(--bg-primary);
  color: var(--text-primary);
  border: 1px solid var(--border-primary);
}

.my-card {
  background: var(--bg-card);
  color: var(--text-primary);
  box-shadow: var(--shadow-md);
}

.my-button {
  background: var(--primary-color);
  color: var(--text-inverse);
  border: none;
}

.my-button:hover {
  background: var(--primary-hover);
}
```

### Method 2: Use Pre-built Theme Classes

```jsx
// Add these classes to your JSX elements
<div className="theme-card">
  <h3 className="theme-text-primary">Title</h3>
  <p className="theme-text-secondary">Description</p>
  <button className="theme-button">Primary Button</button>
  <button className="theme-button secondary">Secondary Button</button>
</div>
```

## 3. Available CSS Variables

### Background Colors

- `--bg-primary`: Main background color
- `--bg-secondary`: Secondary background color
- `--bg-tertiary`: Tertiary background color
- `--bg-card`: Card background color
- `--bg-overlay`: Overlay background color

### Text Colors

- `--text-primary`: Primary text color
- `--text-secondary`: Secondary text color
- `--text-tertiary`: Tertiary text color
- `--text-muted`: Muted text color
- `--text-inverse`: Inverse text color (for dark backgrounds)

### Border Colors

- `--border-primary`: Primary border color
- `--border-secondary`: Secondary border color
- `--border-focus`: Focus state border color

### Interactive Colors

- `--hover-bg`: Hover background color
- `--active-bg`: Active background color
- `--selected-bg`: Selected background color

### Brand Colors

- `--primary-color`: Primary brand color
- `--primary-hover`: Primary hover color
- `--primary-active`: Primary active color
- `--primary-light`: Light primary color

### Status Colors

- `--success-color`: Success color
- `--warning-color`: Warning color
- `--error-color`: Error color
- `--info-color`: Info color

### Shadows

- `--shadow-sm`: Small shadow
- `--shadow-md`: Medium shadow
- `--shadow-lg`: Large shadow

## 4. Example: Converting an Existing Component

### Before (Hardcoded Colors)

```jsx
// MyPage.jsx
function MyPage() {
  return (
    <div style={{ backgroundColor: "#ffffff", color: "#1a1a1a" }}>
      <div style={{ backgroundColor: "#f8f9fa", padding: "20px" }}>
        <h1 style={{ color: "#1a1a1a" }}>My Page</h1>
        <button style={{ backgroundColor: "#16988d", color: "white" }}>
          Click Me
        </button>
      </div>
    </div>
  );
}
```

```css
/* MyPage.css */
.my-page {
  background-color: #ffffff;
  color: #1a1a1a;
}

.my-card {
  background-color: #f8f9fa;
  border: 1px solid #e5e7eb;
}
```

### After (Using Theme System)

```jsx
// MyPage.jsx
import { useTheme } from "../contexts/ThemeContext";
import "./MyPage.css";

function MyPage() {
  const { isDark } = useTheme();

  return (
    <div className="my-page">
      <div className="my-card">
        <h1>My Page</h1>
        <p>Current theme is: {isDark ? "Dark" : "Light"}</p>
        <button className="theme-button">Click Me</button>
      </div>
    </div>
  );
}
```

```css
/* MyPage.css */
.my-page {
  background-color: var(--bg-primary);
  color: var(--text-primary);
  min-height: 100vh;
  transition: background-color 0.3s ease, color 0.3s ease;
}

.my-card {
  background-color: var(--bg-card);
  border: 1px solid var(--border-primary);
  padding: 20px;
  border-radius: 8px;
  box-shadow: var(--shadow-md);
}
```

## 5. Quick Implementation for Existing Pages

### Step 1: Import the hook (if needed)

```jsx
import { useTheme } from "../contexts/ThemeContext";
```

### Step 2: Replace hardcoded colors in CSS

```css
/* Find and replace these patterns: */
background-color: #ffffff; → background-color: var(--bg-primary);
color: #1a1a1a; → color: var(--text-primary);
border: 1px solid #e5e7eb; → border: 1px solid var(--border-primary);
background: #16988d; → background: var(--primary-color);
```

### Step 3: Add transition for smooth theme changes

```css
.your-component {
  transition: background-color 0.3s ease, color 0.3s ease,
    border-color 0.3s ease;
}
```

## 6. Theme Toggle Component Example

```jsx
// ThemeToggle.jsx
import { useTheme } from "../contexts/ThemeContext";
import { Sun, Moon, Monitor } from "lucide-react";

function ThemeToggle() {
  const { theme, changeTheme } = useTheme();

  return (
    <div className="theme-toggle">
      <button
        className={theme === "light" ? "active" : ""}
        onClick={() => changeTheme("light")}
      >
        <Sun size={20} />
      </button>
      <button
        className={theme === "dark" ? "active" : ""}
        onClick={() => changeTheme("dark")}
      >
        <Moon size={20} />
      </button>
      <button
        className={theme === "system" ? "active" : ""}
        onClick={() => changeTheme("system")}
      >
        <Monitor size={20} />
      </button>
    </div>
  );
}
```

## 7. Best Practices

1. **Always use CSS variables** instead of hardcoded colors
2. **Add transitions** for smooth theme switching
3. **Test both themes** when developing components
4. **Use semantic variable names** (e.g., `--text-primary` not `--color-black`)
5. **Avoid inline styles** with hardcoded colors
6. **Use the theme hook** for conditional logic based on theme

## 8. Files Modified/Created

- ✅ `src/contexts/ThemeContext.jsx` - Global theme context
- ✅ `src/styles/theme.css` - Global CSS variables and theme classes
- ✅ `src/main.jsx` - Added ThemeProvider wrapper
- ✅ `src/App.jsx` - Added theme.css import
- ✅ `src/components/AppearancePanel/AppearancePanel.jsx` - Updated to use global theme

The theme system is now ready to use across your entire application! 🎉
