# Subscription System Documentation

## Overview

This subscription system provides a comprehensive solution for managing user subscriptions, feature access control, and billing in your fashion business application.

## Key Components

### 1. Subscription Check (`lib/subscription-check.js`)

- Core subscription validation logic
- Handles trial periods, paid subscriptions, and legacy payment checks
- Admin delegation support
- Test subscription management

### 2. Subscription Hook (`hooks/use-subscription.jsx`)

- React hook for accessing subscription data
- Real-time subscription status updates
- Feature access checking

### 3. Subscription Gate (`components/SubscriptionGate/SubscriptionGate.jsx`)

- Component that wraps features requiring subscription access
- Shows upgrade prompts when access is denied
- Customizable pricing plans display

### 4. Subscription Utils (`lib/subscription-utils.js`)

- Helper functions for feature access checking
- User limit validation
- Plan comparison utilities

### 5. Subscription Constants (`constants/subscription.js`)

- Feature definitions
- Plan configurations
- User limits per plan

## Usage Examples

### Basic Feature Protection

```jsx
import { SubscriptionGate } from "./components/SubscriptionGate/SubscriptionGate";

function CRMPage() {
  return (
    <SubscriptionGate requiredFeature="CRM Tools">
      <div>
        <h1>CRM Dashboard</h1>
        {/* Your CRM content here */}
      </div>
    </SubscriptionGate>
  );
}
```

### Check Feature Access in Components

```jsx
import { useSubscription } from "./hooks/use-subscription";

function MyComponent() {
  const subscription = useSubscription();

  const canAccessInventory = subscription.checkFeature("Inventory Tool");

  return (
    <div>
      {canAccessInventory ? (
        <button>Manage Inventory</button>
      ) : (
        <button disabled>Upgrade to Access Inventory</button>
      )}
    </div>
  );
}
```

### Subscription Status Display

```jsx
import { useSubscription } from "./hooks/use-subscription";

function SubscriptionStatus() {
  const subscription = useSubscription();

  if (subscription.loading) {
    return <div>Loading subscription...</div>;
  }

  return (
    <div>
      <h3>Current Plan: {subscription.planType}</h3>
      <p>Status: {subscription.isSubscribed ? "Active" : "Inactive"}</p>
      {subscription.isTrialActive && <p>Trial Active</p>}
      {subscription.subscriptionEndDate && (
        <p>
          Expires:{" "}
          {new Date(subscription.subscriptionEndDate).toLocaleDateString()}
        </p>
      )}
    </div>
  );
}
```

## Available Plans

### STARTER Plan (₦10,000/month)

- 1 User
- Client Management
- Inventory Tool
- Financial Reports
- Custom Orders
- CRM Tools
- Appointment Scheduling
- Detailed Measurements
- Invoicing
- Order Tracking
- Support

### GROWTH Plan (₦15,000/month) - Most Popular

- Up to 3 Users
- All Starter features
- Design Management
- Notifications
- Calendar Sync
- Enhanced CRM

### PROFESSIONAL Plan (₦25,000/month)

- Up to 10 Users
- All Growth features
- Full Workflow Access
- Priority Notifications
- Priority Support

## Available Features

The system supports the following features:

- `CLIENT_MANAGEMENT` - "Clients Managements"
- `DASHBOARD_ANALYTICS` - "dashboard_analytics"
- `INVENTORY` - "Inventory Management"
- `DESIGN` - "Design Managements"
- `FINANCIAL_REPORTS` - "Financial Management"
- `CUSTOM_ORDERS` - "custom_orders"
- `CRM` - "crm"
- `APPOINTMENTS` - "Appointments Management"
- `MEASUREMENTS` - "measurements"
- `INVOICING` - "Invoices Management"
- `ORDER_TRACKING` - "order_tracking"
- `SUPPORT` - "support"
- `NOTIFICATIONS` - "notifications"
- `CALENDAR_SYNC` - "calendar_sync"
- `ENHANCED_CRM` - "enhanced_crm"
- `FULL_WORKFLOW` - "full_workflow"
- `PRIORITY_NOTIFICATIONS` - "priority_notifications"
- `PRIORITY_SUPPORT` - "priority_support"

## Testing the System

### Add Test Subscription

```javascript
import { addTestSubscription } from "./lib/subscription-check";

// Add a 30-day Growth plan subscription
await addTestSubscription("user@example.com", "user-uuid", {
  planType: "Growth",
  subscriptionType: "paid",
  daysValid: 30,
});
```

### Remove Test Subscription

```javascript
import { removeTestSubscription } from "./lib/subscription-check";

await removeTestSubscription("user@example.com", "user-uuid");
```

## Navigation Routes

- `/subscription` - Subscription management page
- `/subscription-demo` - Demo page showing subscription features

## Admin Features

The system supports admin delegation where invited admins inherit the subscription status of the user who invited them.

## Database Structure

The system expects the following Firestore collections:

- `fashiontally_users` - User subscription data
- `fashiontally_admins` - Admin user data
- `system_settings` - Global subscription settings

### User Document Fields

- `subscriptionType` - "trial", "paid", "free"
- `planType` - "STARTER", "GROWTH", "PROFESSIONAL"
- `isTrialActive` - boolean
- `subscriptionEndDate` - ISO date string
- `isSubscribed` - boolean
- `payment_amount` - number (legacy)
- `payment_date` - ISO date string (legacy)

## Error Handling

The system includes comprehensive error handling and fallback mechanisms:

- Database connection failures
- Invalid user data
- Expired subscriptions
- Global kill-switch support

## Security Features

- Email and UUID-based user lookup
- Admin delegation validation
- Subscription tampering protection
- Graceful degradation on errors

## Customization

You can customize:

- Pricing plans in the components
- Feature lists in constants
- Styling via CSS files
- Subscription validation logic

## Integration Steps

1. Ensure Firebase is configured
2. Import the subscription components
3. Wrap protected features with `SubscriptionGate`
4. Use `useSubscription` hook for status checks
5. Add subscription management routes
6. Configure your pricing and features

This system provides a complete subscription management solution that's ready for production use in your fashion business application.
