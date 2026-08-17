# GitHub Actions — Continuous Integration

## What is Continuous Integration (CI)?

**Continuous Integration (CI)** is a software development practice where developers frequently merge their code into a shared repository. Every time new code is pushed, an automated system builds and tests the project to ensure that the new changes do not break the existing application.

Instead of manually checking whether the project still works after every change, CI automatically performs these tasks and immediately reports whether the code passes or fails. This helps developers detect bugs early, maintain code quality, and collaborate more efficiently.

---

## What is GitHub Actions?

**GitHub Actions** is GitHub's built-in automation platform that enables developers to automate software development tasks directly within a GitHub repository.

GitHub Actions uses **workflows**, written in **YAML (`.yml`)** files and stored inside the `.github/workflows/` directory of the project.

A workflow can automatically perform tasks such as:

- Building the project
- Running automated tests
- Checking code quality
- Generating documentation
- Deploying applications

These workflows are triggered by events such as pushing code, creating a pull request, or manually starting the workflow.

For the **JU Campus Security and Incident Management System (JU-CSIMS)**, GitHub Actions serves as the project's **Continuous Integration (CI)** tool.

---

## Why We Use GitHub Actions

GitHub Actions helps maintain project quality by automatically verifying every code change before it is merged.

### Advantages

| Advantage | Description |
|---|---|
| Native GitHub integration | No external CI server required |
| Automatic triggers | Runs on every push or Pull Request |
| Simple configuration | Workflows defined in YAML |
| Broad compatibility | Supports React, Node.js, Express, and MySQL |
| Detailed logs | Build and test output visible per step |
| Multi-platform | Supports Linux, Windows, and macOS runners |
| Extensible | Large marketplace of reusable Actions |
| Early bug detection | Catches issues before code is merged |

---

## How GitHub Actions Works

The following workflow is used in the JU-CSIMS project:

```
Developer writes code
        │
        ▼
Commit Changes
        │
        ▼
Push to GitHub Repository
        │
        ▼
GitHub detects the push event
        │
        ▼
GitHub Actions starts the workflow
        │
        ▼
Checkout Repository
        │
        ▼
Setup Node.js
        │
        ▼
Install Dependencies
        │
        ▼
Run ESLint
        │
        ▼
Run Jest Tests
        │
        ▼
Run Supertest API Tests
        │
        ▼
Build Project
        │
        ▼
PASS / FAIL Report
```

If every step succeeds, the workflow passes. If any step fails, GitHub immediately reports the error.

---

## Basic Workflow Components

A workflow consists of five core components.

### 1. Workflow

A workflow is the complete automation process. It can install dependencies, run tests, and build the project. Each workflow is stored as a `.yml` file inside:

```
.github/workflows/
```

### 2. Trigger (`on`)

A trigger specifies when the workflow should execute.

```yaml
on:
  push:
    branches:
      - main
      - develop
  pull_request:
    branches:
      - main
```

In JU-CSIMS, the workflow runs whenever:
- Code is pushed to `main` or `develop`
- A Pull Request targeting `main` is created

### 3. Jobs

A job is a collection of related tasks. A workflow can have one or multiple jobs. In JU-CSIMS, the primary job is **Build and Test**.

### 4. Runner (`runs-on`)

A runner is the virtual machine where the workflow executes.

```yaml
runs-on: ubuntu-latest
```

GitHub automatically provisions a fresh Ubuntu machine, executes all configured tasks, and tears it down afterward.

### 5. Steps

Each job consists of several steps executed sequentially:

```
Checkout Repository
        ↓
Install Node.js
        ↓
Install Dependencies
        ↓
Run ESLint
        ↓
Run Tests
        ↓
Build Project
```

---

## Setting Up GitHub Actions

### Step 1: Prerequisites

Before configuring GitHub Actions, ensure you have:

- Git installed
- A GitHub account
- Node.js installed
- JU-CSIMS project pushed to GitHub

### Step 2: Create the Workflow Directory

Inside the project root, create the following directory structure:

```
.github/
    └── workflows/
```

### Step 3: Create the Workflow File

Inside the `workflows/` folder, create:

```
ci.yml
```

GitHub automatically detects workflow files placed in this directory.

The resulting project structure should look like:

```
JU-CSIMS/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── client/
├── server/
├── package.json
└── README.md
```

### Step 4: Add Workflow Configuration

Add the following configuration to `ci.yml`:

```yaml
name: JU-CSIMS Continuous Integration

on:
  push:
    branches:
      - main
      - develop

  pull_request:
    branches:
      - main

jobs:
  build-and-test:

    runs-on: ubuntu-latest

    steps:

      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install Dependencies
        run: npm install

      - name: Run ESLint
        run: npm run lint

      - name: Run Unit Tests
        run: npm test

      - name: Build Project
        run: npm run build
```

> **Note:** The commands `npm run lint`, `npm test`, and `npm run build` must be defined in the project's `package.json` scripts section.

---

## Understanding the Workflow Keywords

| Keyword | Purpose |
|---|---|
| `name` | Name of the workflow displayed in GitHub |
| `on` | Defines when the workflow starts |
| `jobs` | Groups related tasks together |
| `runs-on` | Specifies the operating system (runner) |
| `steps` | Individual tasks executed sequentially |
| `uses` | Executes a reusable GitHub Action |
| `run` | Executes a shell command |

---

## Testing the Workflow

After creating the workflow file, commit and push the changes:

```bash
git add .
git commit -m "Add GitHub Actions CI workflow"
git push origin main
```

GitHub will automatically start the workflow. To view execution results:

1. Open the GitHub repository.
2. Click the **Actions** tab.
3. Select **JU-CSIMS Continuous Integration**.
4. Open the latest workflow run.
5. Inspect individual steps and their output.

---

## Workflow Results

### Successful Execution

A passing workflow displays a green check mark for every step:

```
✓ Checkout Repository
✓ Setup Node.js
✓ Install Dependencies
✓ Run ESLint
✓ Run Unit Tests
✓ Build Project
✓ Workflow Passed
```

### Failed Execution

If a step fails, GitHub highlights it and shows the relevant error log:

```
✓ Checkout Repository
✓ Setup Node.js
✓ Install Dependencies
✗ Run Unit Tests

  Error:
    Expected: 200
    Received: 500
```

The logs indicate exactly which step failed, making it straightforward to identify and fix the issue. After fixing, the developer pushes again and GitHub Actions re-runs the workflow automatically.

---

## Conclusion

GitHub Actions provides an automated Continuous Integration solution for the JU Campus Security and Incident Management System. It automatically builds the project, checks code quality, executes tests, and reports results whenever new code is pushed.

By integrating these automated checks into the development workflow, the team can:

- Identify issues early
- Maintain consistent software quality
- Ensure only stable code is merged into the `main` branch