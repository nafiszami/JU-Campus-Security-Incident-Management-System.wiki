# Jest — Testing Guide
### JU Campus Security and Incident Management System

> Jest is the unit testing framework selected for the JU Campus Security and Incident Management System, a JavaScript project built with React.js and Express.js.

---

## Table of Contents

1. [What is Jest?](#1-what-is-jest)
2. [Installation](#2-installation)
3. [Basic Workflow](#3-basic-workflow)
4. [Test Structure](#4-test-structure)
5. [Common Matchers](#5-common-matchers)
6. [describe() — Grouping Tests](#6-describe----grouping-tests)
7. [Mocking](#7-mocking)
8. [Testing Asynchronous Code](#8-testing-asynchronous-code)
9. [Setup and Teardown](#9-setup-and-teardown)
10. [Code Coverage](#10-code-coverage)
11. [React and Express Integration](#11-react-and-express-integration)
12. [Project Test Structure](#12-project-test-structure)
13. [Feature-by-Feature Test Plan](#13-feature-by-feature-test-plan)
14. [Advantages and Disadvantages](#14-advantages-and-disadvantages)
15. [Jest vs Other Tools](#15-jest-vs-other-tools)
16. [Quick Reference](#16-quick-reference)
17. [References](#17-references)

---

## 1. What is Jest?

Jest is a JavaScript testing framework originally developed at Facebook. It provides a test runner, assertions, mocking, and coverage reporting in a single package — no separate tools needed.

Jest can test:

- JavaScript functions and business logic
- React components
- Node.js / Express code
- Asynchronous functions and modules

For this project, Jest will be used to verify the core business logic across all 12 features, including functions such as `checkRestrictedVisitor()`, `recordVehicleEntry()`, `submitReport()`, `assignReport()`, `authenticateUser()`, and `checkUserRole()`.

---

## 2. Installation

Install Jest as a dev dependency:

```bash
npm install --save-dev jest
```

Add a test script to `package.json`:

```json
{
  "scripts": {
    "test": "jest",
    "test:coverage": "jest --coverage",
    "test:watch": "jest --watch"
  }
}
```

Run all tests:

```bash
npm test
```

---

## 3. Basic Workflow

```
Write a function
       ↓
Create a .test.js file
       ↓
Write test cases
       ↓
Run npm test
       ↓
PASS / FAIL
       ↓
Fix code if test fails
       ↓
Run npm test --coverage
```

Test files use `.test.js` or `.spec.js` suffixes and sit alongside the source files or inside a dedicated `__tests__` folder.

---

## 4. Test Structure

Every Jest test is built from three parts:

| Part | What it does | Example |
|---|---|---|
| `test()` | Defines one test case | `test('blocks restricted visitor', () => { })` |
| `expect()` | Wraps the actual value | `expect(checkRestrictedVisitor(visitor))` |
| **Matcher** | Compares actual vs expected | `.toBe(true)` |

A minimal working example:

```js
// sum.js
function sum(a, b) {
    return a + b;
}
module.exports = sum;

// sum.test.js
const sum = require('./sum');

test('adds two numbers', () => {
    expect(sum(2, 3)).toBe(5);
});
```

Jest output:

```
PASS  ./sum.test.js
✓ adds two numbers
```

---

## 5. Common Matchers

| Matcher | Use For | Example |
|---|---|---|
| `.toBe()` | Exact primitive values | `expect(result).toBe(true)` |
| `.toEqual()` | Objects and arrays | `expect(visitor).toEqual({ name: 'Rahim', status: 'Inside Campus' })` |
| `.toBeTruthy()` | Value is truthy | `expect(isLoggedIn).toBeTruthy()` |
| `.toBeFalsy()` | Value is falsy | `expect(isRestricted).toBeFalsy()` |
| `.toContain()` | Array includes a value | `expect(roles).toContain('Security Officer')` |
| `.toHaveLength()` | Array or string length | `expect(filteredReports).toHaveLength(3)` |
| `.toThrow()` | Function throws an error | `expect(() => closeReport(closedReport)).toThrow()` |
| `.toHaveBeenCalled()` | Mock function was called | `expect(notifySecurityOfficer).toHaveBeenCalled()` |

---

## 6. describe() — Grouping Tests

`describe()` groups related tests under one named block. Each block maps to one feature or one area of business logic. This keeps test output readable and organizes tests by responsibility.

```js
describe('Restricted Visitor Management', () => {

    test('blocks a restricted visitor at entry', () => { ... });
    test('allows entry for an unrestricted visitor', () => { ... });
    test('auto-expires a temporary restriction after the end date', () => { ... });

});

describe('Vehicle Entry and Exit', () => {

    test('records a valid vehicle entry', () => { ... });
    test('rejects a blacklisted vehicle and notifies the security officer', () => { ... });
    test('records vehicle exit and updates the entry record', () => { ... });

});
```

For this project, each feature from the user stories will have its own `describe()` block, with individual `test()` cases corresponding to the acceptance criteria scenarios.

---

## 7. Mocking

A mock is a fake function used in place of a real dependency — such as a database call, a notification service, or an audit logger — so tests stay fast and isolated.

```js
const notifySecurityOfficer = jest.fn();
const saveToAuditLog        = jest.fn();

// Call the function under test with the mocks injected
registerVisitor(restrictedVisitor, { notifySecurityOfficer, saveToAuditLog });

expect(notifySecurityOfficer).toHaveBeenCalled();
expect(saveToAuditLog).toHaveBeenCalled();
```

**Why mocking matters for this project:**

| Benefit | Example in this project |
|---|---|
| No real database needed | Test `registerVisitor()` without inserting into MySQL |
| Control what dependencies return | Simulate a visitor being on the restricted list |
| Verify side effects | Confirm the audit log was written when a blacklisted vehicle is detected |
| Isolate business logic | Test `validateStatusTransition()` without a full report in the database |

---

## 8. Testing Asynchronous Code

Express routes and database operations in this project use `async/await`. Jest supports it natively using the same syntax as production code.

```js
test('registers a visitor asynchronously', async () => {
    const visitor = { category: 'Guest Visitor', name: 'Dr. Karim' };
    const result  = await registerVisitor(visitor);
    expect(result.visitorId).toBeDefined();
});
```

For rejected promises, Jest provides `.rejects`:

```js
test('rejects if visitor ID is not found', () => {
    return expect(findVisitor('INVALID-ID')).rejects.toThrow('Visitor not found');
});
```

---

## 9. Setup and Teardown

Jest provides lifecycle hooks to prepare and clean state around tests.

| Hook | When it runs |
|---|---|
| `beforeEach()` | Before every individual test in a block |
| `afterEach()` | After every individual test in a block |
| `beforeAll()` | Once before all tests in a block |
| `afterAll()` | Once after all tests in a block |

```js
describe('Campus Entry and Exit', () => {

    beforeEach(() => {
        // Reset visitor state before each test
    });

    afterEach(() => {
        // Clear mock call records
        jest.clearAllMocks();
    });

});
```

---

## 10. Code Coverage

Run coverage to measure how much of the codebase is exercised by tests:

```bash
npx jest --coverage
```

Jest reports four metrics:

| Metric | What it measures |
|---|---|
| **Statements** | Percentage of code statements executed |
| **Branches** | Percentage of if/else paths taken |
| **Functions** | Percentage of functions called |
| **Lines** | Percentage of source lines executed |

Coverage gaps point directly to untested parts of the codebase, which is especially useful when reviewing the logic for features like report status transitions and role-based access control.

---

## 11. React and Express Integration

### React Frontend

For testing React components — such as the login form, report submission form, or visitor registration UI — Jest is paired with **React Testing Library**:

```
React
  └── Jest + React Testing Library
```

### Express Backend

For business logic and controllers, Jest tests functions directly. For HTTP endpoint testing, Jest is paired with **Supertest**:

```
Express.js
  └── Jest + Supertest
```

> Jest is the testing framework. Supertest tests HTTP endpoints. React Testing Library tests UI components. They are complementary, not interchangeable.

---

## 12. Project Test Structure

```
src/
├── controllers/
├── models/
├── services/
├── utils/
│
└── __tests__/
    ├── restrictedVisitor.test.js     # Feature 7  — Restricted Visitor Management
    ├── vehicle.test.js               # Feature 8  — Vehicle Entry and Exit
    ├── visitor.test.js               # Feature 5  — Register Visitor
    ├── campusEntry.test.js           # Feature 6  — Campus Entry and Exit
    ├── report.submit.test.js         # Feature 1  — Submit Report
    ├── report.filter.test.js         # Feature 2  — View and Filter Reports
    ├── report.assign.test.js         # Feature 3  — Assign Report
    ├── report.close.test.js          # Feature 4  — Update and Close Report
    ├── guard.scheduling.test.js      # Feature 9  — Guard Scheduling
    ├── guard.attendance.test.js      # Feature 10 — Guard Attendance
    ├── authentication.test.js        # Feature 11 — User Login and Logout
    └── accessControl.test.js         # Feature 12 — Role-Based Access Control
```

---

## 13. Feature-by-Feature Test Plan

| Feature | Key Functions | Scenarios to Test |
|---|---|---|
| **F1 — Submit Report** | `submitReport()`, `validateReportFields()`, `detectDuplicateReport()` | Valid submission, missing fields, duplicate detection, high-priority alert, network failure handling |
| **F2 — View & Filter Reports** | `filterReports()`, `searchReports()`, `checkReportAccess()` | Filter by status and date, role-based access, no results found |
| **F3 — Assign Report** | `assignReport()`, `reassignReport()` | Pending → Assigned transition, closed report blocks assignment, reassignment history recorded |
| **F4 — Update / Close Report** | `updateReportStatus()`, `closeReport()`, `validateStatusTransition()` | Valid transitions, invalid transitions blocked, notes required for Resolved, read-only after Closed |
| **F5 — Register Visitor** | `registerVisitor()`, `verifyBiometric()`, `validateVisitorCategory()` | Unique Visitor ID generated, restricted visitor blocked and logged, biometric enforced for contractors |
| **F6 — Campus Entry / Exit** | `recordEntry()`, `recordExit()`, `checkDuplicateEntry()`, `validateTemporaryPass()` | Entry recorded, duplicate blocked, expired pass denied, exit without active entry blocked |
| **F7 — Restricted Visitor** | `checkRestrictedVisitor()`, `addRestrictedVisitor()`, `handleExceptionRequest()` | Visitor blocked at gate, temporary restriction auto-expires, exception request notifies officer and proctor |
| **F8 — Vehicle Entry / Exit** | `recordVehicleEntry()`, `recordVehicleExit()`, `validateVehicleNumber()`, `checkBlacklistedVehicle()` | Valid entry recorded, invalid number rejected, blacklisted vehicle blocked and logged, exit updates record |
| **F9 — Guard Scheduling** | `generateDailyRoster()`, `markGuardOnLeave()`, `overrideRosterAssignment()` | Roster generated, unassigned flagged when no guard available, leave triggers reassignment attempt |
| **F10 — Guard Attendance** | `checkIn()`, `checkOut()`, `markAbsent()`, `validateCheckOut()` | Present, Late auto-marked, Absent auto-marked at shift end, check-out without check-in rejected |
| **F11 — Login / Logout** | `authenticateUser()`, `logoutUser()`, `expireSession()` | Valid login, invalid credentials return generic message, inactive account denied, session expires on inactivity |
| **F12 — RBAC** | `checkUserRole()`, `validateAccess()`, `createUserAccount()` | Role-appropriate access granted, unauthorized access denied, duplicate email rejected on account creation |

---

## 14. Advantages and Disadvantages

### Advantages

| Advantage | Explanation |
|---|---|
| **All-in-one** | Test runner, assertions, mocking, and coverage in one package — no extra tools required. |
| **Simple syntax** | `test()`, `expect()`, and matchers are straightforward to learn and read. |
| **Fast execution** | Runs tests in parallel; watch mode re-runs only changed files. |
| **Clear error output** | When a test fails, Jest shows expected vs received values side by side. |
| **Built-in mocking** | `jest.fn()` isolates functions from real databases and external services. |
| **React and Node support** | Works naturally with both the React frontend and the Express backend of this project. |

### Disadvantages

- Configuration can become complex as the project grows.
- React component testing requires React Testing Library as an additional dependency.
- HTTP endpoint testing requires Supertest on top of Jest.
- Over-mocking can make tests pass while real integrations still fail.
- Large test suites require deliberate organization to stay maintainable.

---

## 15. Jest vs Other Tools

| Tool | Primary Purpose |
|---|---|
| **Jest** | JavaScript unit testing — primary framework for this project |
| **Vitest** | Modern, Vite-native alternative to Jest with a similar API |
| **Mocha** | Older test runner; requires a separate assertion library such as Chai |
| **React Testing Library** | Tests React component behaviour from the user's perspective |
| **Supertest** | Makes real HTTP requests against an Express app for endpoint testing |
| **Swagger** | Documents and explores REST APIs — does not test business logic |

---

## 16. Quick Reference

> **Jest = JavaScript testing framework**

| # | Concept | What it does |
|---|---|---|
| 1 | `test()` | Defines one test case |
| 2 | `expect()` | Wraps the actual value to be checked |
| 3 | **Matchers** | Compare actual vs expected — `.toBe`, `.toEqual`, `.toThrow`, etc. |
| 4 | `describe()` | Groups related tests — one block per feature |
| 5 | **Mocks** | Replace real dependencies such as database calls and notification services |
| 6 | `async / await` | Test asynchronous functions with the same syntax as production code |
| 7 | `--coverage` | Report what percentage of the codebase is exercised by tests |

---

## 17. References

- [Jest Official Documentation](https://jestjs.io/docs/getting-started)
- [Jest Expect API](https://jestjs.io/docs/expect)
- [Jest Mock Functions](https://jestjs.io/docs/mock-function-api)
- [Jest Globals and Lifecycle Hooks](https://jestjs.io/docs/api)
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro)
- [Supertest — npm](https://www.npmjs.com/package/supertest)