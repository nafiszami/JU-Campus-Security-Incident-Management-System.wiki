# JU Campus Security and Incident Management System

# Coding Standard

**Authors:**
- Abdur Rob Mridha, Tamjidul Islam Mohim, Qazi Ibnul Nafis

---

# Purpose

This coding standard establishes a consistent set of rules for writing JavaScript code in the **JU Campus Security and Incident Management System**. Following these guidelines improves code readability, maintainability, collaboration, and reduces potential bugs throughout the software development lifecycle.

Our project follows the **Airbnb JavaScript Style Guide** and enforces these standards using **ESLint** and **Prettier**.

---

# Naming Conventions

## 1. Variables

Use **camelCase** for variable names.

### Good Practice

```javascript
const visitorName = 'John';
const incidentReport = {};
```

### Bad Practice

```javascript
const Visitor_Name = 'John';
const visitor_name = 'John';
```

**ESLint Rule:** `camelcase`

---

## 2. Functions

Use **camelCase** with meaningful verb-based names.

### Good Practice

```javascript
function registerVisitor() {}

function generateGatePass() {}

function reportIncident() {}
```

### Bad Practice

```javascript
function visitor() {}

function data() {}
```

**ESLint Rule:** `camelcase`

---

## 3. Constants

Use **UPPER_SNAKE_CASE**.

### Good Practice

```javascript
const API_URL = '';
const MAX_LOGIN_ATTEMPTS = 5;
const DEFAULT_ROLE = 'Visitor';
```

### Bad Practice

```javascript
const apiUrl = '';
const MaxAttempts = 5;
```

---

## 4. Classes

Use **PascalCase**.

### Good Practice

```javascript
class VisitorService {}

class IncidentController {}

class AuthenticationService {}
```

### Bad Practice

```javascript
class visitorService {}
```

**ESLint Rule:** `new-cap`

---

## 5. React Components

React component names must use **PascalCase**.

```jsx
<VisitorCard />
<IncidentTable />
<GatePassForm />
```

---

## 6. Boolean Variables

Boolean variables should begin with **is**, **has**, **can**, or **should**.

### Good Practice

```javascript
const isVerified = true;
const hasPermission = false;
const canEnterCampus = true;
const shouldNotifyAdmin = true;
```

### Bad Practice

```javascript
const verified = true;
const permission = false;
```

---

# File Naming

Use descriptive file names.

## React Components

Use **PascalCase**.

```text
VisitorCard.jsx
IncidentTable.jsx
LoginPage.jsx
```

## Utility, Service and Controller Files

Use **camelCase**.

```text
visitorService.js
authController.js
validationHelper.js
```

---

# Import Order

Arrange imports in the following order:

1. Node.js built-in modules
2. External libraries
3. Internal modules
4. Relative imports
5. Stylesheets

```javascript
import fs from 'fs';

import express from 'express';

import authMiddleware from '../middleware/authMiddleware.js';

import './Login.css';
```

---

# Layout Conventions

## 1. Indentation

Use **2 spaces**.

**ESLint Rule:** `indent`

---

## 2. Maximum Line Length

Keep lines within **100 characters**.

**ESLint Rule:** `max-len`

---

## 3. Semicolons

Always terminate statements with semicolons.

### Good Practice

```javascript
const user = {};
```

### Bad Practice

```javascript
const user = {}
```

**ESLint Rule:** `semi`

---

## 4. Quotes

Use **single quotes**.

### Good Practice

```javascript
const role = 'Security Officer';
```

### Bad Practice

```javascript
const role = "Security Officer";
```

**ESLint Rule:** `quotes`

---

## 5. Curly Braces

Always use curly braces for control statements.

### Good Practice

```javascript
if (isVerified) {
  allowEntry();
}
```

### Bad Practice

```javascript
if (isVerified)
  allowEntry();
```

**ESLint Rule:** `curly`

---

## 6. Spaces

Use spaces around operators and after commas.

### Good Practice

```javascript
const total = a + b;

createUser(name, email);
```

### Bad Practice

```javascript
const total=a+b;

createUser(name,email);
```

**ESLint Rules**

- `space-infix-ops`
- `comma-spacing`

---

## 7. Blank Lines

Leave a blank line between logical code blocks and functions.

**ESLint Rule:** `padding-line-between-statements`

---

# JavaScript Conventions

## 1. Use `const` by Default

Use `const` whenever reassignment is unnecessary.

```javascript
const officer = {};
```

Use `let` only when reassignment is required.

Never use `var`.

**ESLint Rules**

- `prefer-const`
- `no-var`

---

## 2. Strict Equality

Always use `===` and `!==`.

### Good Practice

```javascript
if (role === 'Admin') {}
```

### Bad Practice

```javascript
if (role == 'Admin') {}
```

**ESLint Rule:** `eqeqeq`

---

## 3. Template Literals

Use template literals instead of string concatenation.

### Good Practice

```javascript
const message = `Welcome ${userName}`;
```

### Bad Practice

```javascript
const message = 'Welcome ' + userName;
```

**ESLint Rule:** `prefer-template`

---

## 4. Destructuring

Prefer object and array destructuring.

```javascript
const { name, email } = user;
```

**ESLint Rule:** `prefer-destructuring`

---

## 5. Arrow Functions

Use arrow functions for callbacks and anonymous functions.

```javascript
users.map((user) => user.name);
```

**ESLint Rule:** `prefer-arrow-callback`

---

## 6. Async/Await

Prefer `async/await` instead of chained Promises.

### Good Practice

```javascript
async function registerVisitor(id) {
  const visitor = await Visitor.findById(id);
  return visitor;
}
```

### Bad Practice

```javascript
Visitor.findById(id)
  .then(...)
  .catch(...);
```

---

# Function Standards

- Keep each function focused on one responsibility.
- Use meaningful names.
- Keep functions as short as possible.
- Avoid deeply nested conditions.
- Return early whenever possible.
- Avoid duplicate code.
- Break large functions into reusable helper functions.

---

# Error Handling

- Handle all asynchronous operations using `try...catch`.
- Never ignore Promise rejections.
- Return meaningful error messages.
- Log unexpected server errors.
- Avoid exposing sensitive information in error responses.

### Example

```javascript
try {
  const visitor = await Visitor.findById(id);
  return visitor;
} catch (error) {
  console.error(error);
}
```

---

# React Conventions

- Use functional components.
- Prefer React Hooks.
- Custom hooks must begin with `use`.
- Keep components small and reusable.
- Avoid unnecessary prop drilling.

### Example

```javascript
useAuth();

useIncident();
```

---

# Comments

## Single-line Comments

Use comments only when they improve understanding.

```javascript
// Validate visitor identity before entry.
```

---

## Multi-line Comments

Use block comments for complex logic.

```javascript
/*
 * Generate a temporary pass
 * after successful verification.
 */
```

---

## JSDoc Comments

Document exported functions.

```javascript
/**
 * Registers a new visitor.
 *
 * @param {Object} visitor
 * @returns {Promise<Object>}
 */
```

---

# Prettier

Prettier is used for automatic code formatting.

## Formatting Rules

- 2-space indentation
- Single quotes
- Semicolons enabled
- Maximum line width: 100 characters
- Trailing commas where appropriate

Developers should format code before committing changes.

---

# ESLint

ESLint is used to automatically enforce this coding standard.

## Benefits

- Detects coding mistakes
- Enforces consistent style
- Prevents common JavaScript errors
- Integrates with Visual Studio Code
- Automatically fixes many formatting issues using `eslint --fix`

---

# Why Airbnb JavaScript Style Guide?

The project adopts the **Airbnb JavaScript Style Guide** because it:

- Promotes readable and consistent code.
- Encourages modern ES6+ JavaScript practices.
- Is widely used in the software industry.
- Integrates seamlessly with ESLint.
- Reduces code review effort.
- Improves maintainability across team members.

---

# Commit Message Convention

Use clear and descriptive commit messages.

### Examples

```text
feat: add visitor registration

fix: resolve login validation bug

docs: update coding standards

refactor: simplify incident controller

style: format code with prettier
```

---

# References

- Airbnb JavaScript Style Guide  
  https://github.com/airbnb/javascript

- ESLint Documentation  
  https://eslint.org/

- Prettier Documentation  
  https://prettier.io/

- React Documentation  
  https://react.dev/

- Node.js Documentation  
  https://nodejs.org/en

---

# Compliance

All contributors to the **JU Campus Security and Incident Management System** are expected to follow these coding standards.

Every pull request should comply with these conventions before being reviewed or merged. Code that does not comply with the established standards should be revised prior to integration into the main branch.

Following these guidelines ensures consistent, maintainable, and high-quality software throughout the project lifecycle.