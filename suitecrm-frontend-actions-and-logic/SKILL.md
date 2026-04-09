---
name: suitecrm-frontend-actions-and-logic
description: Implement SuiteCRM 8 frontend actions, field logic, panel logic, and display rules. Use when working on Angular-based field actions (clear, copy, backend calculation), display/required logic, value updates, and process-driven menu links.
---

# SuiteCRM Frontend Actions and Logic

## Purpose
Implement frontend actions, field logic, panel logic, and display rules in SuiteCRM 8.x extensions. Covers field actions (clear, copy, backend calculation), logic operators, process-driven menu links, display/required field logic, value updates, and custom panel logic.

## Use this skill when
- Adding a field action (clear value, copy value, backend calculation)
- Configuring field display logic (show/hide based on conditions)
- Configuring required field logic (make field required conditionally)
- Adding custom panel/tab display logic
- Creating process-driven module menu links
- Updating field values based on frontend logic
- Updating field values based on backend calculations

## Do not use this skill when
- Implementing backend business logic (use `suitecrm-save-handlers` or `suitecrm-process-api`)
- Defining field metadata (use `suitecrm-metadata-and-field-config`)
- Setting up the extension itself (use `suitecrm-frontend-extension-88x-setup`)

## Version applicability
SuiteCRM 8.8+ (frontend architecture)

## Inputs expected
- Target field(s) or panel(s)
- The condition logic (when to show/hide, require, update)
- Whether the logic is frontend-only or requires backend calculation

## Procedure

### Step 1: Understand the logic categories

| Category | Purpose |
|---|---|
| **Field Actions** | Actions triggered on a field: clear, copy, backend calculation |
| **Field Display Logic** | Show/hide a field based on conditions |
| **Required Field Logic** | Make a field conditionally required |
| **Value Updates** | Update a field value based on frontend logic |
| **Backend Calculation** | Update a field value based on backend calculation |
| **Panel Logic** | Show/hide panels/tabs based on conditions |
| **Process-Driven Menus** | Module menu links driven by backend processes |

### Step 2: Field Actions

**Clear field action** — Resets a field value:
```typescript
// In extension module, register the clear action for a field
// Configuration-driven: define the action in field config
```

**Copy field action** — Copies value from one field to another:
```typescript
// Configuration-driven: define source and target fields
```

**Backend calculation field action** — Triggers a backend calculation and updates the field:
```typescript
// Uses Process API to fetch backend result and update field value
```

### Step 3: Display and Required Logic

**Field Display Logic** — Show/hide based on conditions:
```typescript
// Logic operators determine visibility
// Example: Show field B only when field A has a specific value
```

**Required Field Logic** — Conditionally require a field:
```typescript
// Logic operators determine required status
// Example: Make "Reason" required when "Status" is set to "Rejected"
```

**Panel/Tab Display Logic** — Show/hide entire panels:
```typescript
// Logic operators determine panel visibility
// Example: Show "Billing" tab only for Customer-type Accounts
```

### Step 4: Logic Operators

SuiteCRM 8 frontend supports logic operators for combining conditions:
- AND, OR, NOT combinations
- Field value comparisons
- Boolean conditions

### Step 5: Value Updates

**Frontend value update** — Update field value based on frontend logic:
```typescript
// Example: When field A changes, set field B to a computed value
```

**Backend value update** — Update field value based on backend calculation:
```typescript
// Triggers a Process API call to fetch computed value from backend
// Updates the field when the response returns
```

### Step 6: Process-Driven Module Menu Links

Create menu links that trigger backend processes:
```typescript
// Menu item configuration references a Process API type
// Clicking the menu item executes the backend process
// Result may update the UI, navigate, or trigger an action
```

### Step 7: Action Display Logic

Control when an action button is visible/enabled:
```typescript
// Display logic for action buttons
// Example: Show "Approve" button only when Status is "Pending"
```

### Step 8: Register in extension.module.ts

All custom logic must be registered in the extension module:
```typescript
import {NgModule} from '@angular/core';
import {CommonModule} from '@angular/common';
import {MyCustomFieldLogicService} from './services/my-custom-field-logic.service';

@NgModule({
    declarations: [],
    imports: [CommonModule],
    providers: [MyCustomFieldLogicService],
})
export class ExtensionModule {
    constructor(private logicService: MyCustomFieldLogicService) {
        this.logicService.init();
    }

    init(): void {
        // Initialization logic
    }
}
```

## Files, paths, and artifacts

### Key paths
| Path | Purpose |
|---|---|
| `extensions/<name>/app/src/` | Extension source code |
| `extensions/<name>/app/src/components/` | Custom components |
| `extensions/<name>/app/src/services/` | Custom services |
| `extensions/<name>/app/src/fields/` | Custom field components |
| `extensions/<name>/app/src/extension.module.ts` | Module registration |

### Configuration patterns
- Field actions: Configuration-driven via field definition metadata
- Display/required logic: Configuration-driven via logic operators
- Custom services: Registered in extension.module.ts providers
- Process-driven menus: Reference Process API types in menu config

## Validation
- Custom logic is registered in extension.module.ts
- Field actions trigger correctly on user interaction
- Display logic shows/hides fields as expected
- Required logic enforces validation correctly
- Backend calculations return valid results
- Panel logic shows/hides tabs as expected

## Common pitfalls
- **Not registering services in providers**: Services won't be injected
- **Mixing frontend and backend logic**: Frontend logic runs in browser; backend calculations require Process API
- **Not handling async backend calls**: Backend calculations are async; handle loading/error states
- **Confusing display and required logic**: Display controls visibility; required controls validation

## Escalation / handoff
- → `suitecrm-frontend-extension-88x-setup` for extension setup and build
- → `suitecrm-process-api` for backend calculations triggered from frontend
- → `suitecrm-metadata-and-field-config` for field-level metadata (async validators, init defaults)
- → `suitecrm-architecture-map` for deciding frontend vs backend mechanism

## Examples
- "Clear a field when another field changes" → Field action with onDependencyChange trigger
- "Show a field only when the record type is 'Customer'" → Field display logic
- "Make a field required when status is 'Rejected'" → Required field logic
- "Calculate tax from backend when amount changes" → Backend calculation field action
- "Add a menu link that generates a PDF" → Process-driven module menu link → Process API
