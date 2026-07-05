# JSDoc — A Complete Guide to JavaScript Documentation
 
> Structured comments that power IDE tooltips, generate HTML docs, and validate types — without a separate documentation file.
 
---
 
## Table of Contents
 
1. [Introduction](#1-introduction)
2. [Installation](#2-installation)
3. [Core Syntax](#3-core-syntax)
4. [Tag Reference](#4-tag-reference)
5. [Usage and Patterns](#5-usage-and-patterns)
6. [Tooling Integration](#6-tooling-integration)
7. [Advantages and Disadvantages](#7-advantages-and-disadvantages)
8. [Best Practices](#8-best-practices)
9. [References](#9-references)
---
 
## 1. Introduction
 
JSDoc is a documentation standard for JavaScript and TypeScript. By writing structured comment blocks directly above functions, classes, methods, and variables, developers give tools — editors, documentation generators, and type checkers — everything they need to help, without any separate documentation file.
 
A single JSDoc comment does three jobs at once:
 
- Powers IDE autocomplete and hover-tooltips for every developer using the codebase.
- Generates a browsable HTML documentation site with a single CLI command.
- Lets TypeScript's checker validate types inside plain JavaScript files when `checkJs` is enabled.
Because the comments live directly above the code they describe, they are refactored and moved together with it. There is no separate documentation file to keep in sync.
 
---
 
## 2. Installation
 
JSDoc is distributed as an npm package. It can be installed globally as a CLI tool available across all projects, or locally as a dev dependency pinned to a specific project.
 
### 2.1 Prerequisites
 
JSDoc requires Node.js (version 14 or higher). Confirm it is present before proceeding:
 
```bash
node --version
npm --version
```
 
---
 
### 2.2 Windows
 
**Install Node.js**
 
- Download the Windows Installer (`.msi`) from https://nodejs.org and run it, or
- Use winget: `winget install OpenJS.NodeJS`
- Use Chocolatey: `choco install nodejs`
**Install JSDoc**
 
```bash
# Global install (available as a CLI command everywhere)
npm install -g jsdoc
 
# Project-level dev dependency
npm install -D jsdoc
```
 
> **Note:** If you see a permission error, open Command Prompt or PowerShell as Administrator.
 
---
 
### 2.3 macOS
 
**Install Node.js**
 
- Download the macOS installer from https://nodejs.org, or
- Use Homebrew: `brew install node`
- Use nvm (recommended for managing multiple Node versions):
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
nvm install --lts
```
 
**Install JSDoc**
 
```bash
# Global
npm install -g jsdoc
 
# Dev dependency
npm install -D jsdoc
```
 
> **Note:** If you get an `EACCES` error when installing globally, use nvm — never use `sudo npm install -g`.
 
---
 
### 2.4 Linux — Ubuntu / Debian
 
```bash
# Add NodeSource LTS repository, then install Node
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt-get install -y nodejs
 
# Install JSDoc globally
npm install -g jsdoc
 
# Or as a dev dependency
npm install -D jsdoc
```
 
---
 
### 2.5 Linux — Fedora / RHEL / CentOS
 
```bash
# Add NodeSource LTS repository, then install Node
curl -fsSL https://rpm.nodesource.com/setup_lts.x | sudo bash -
sudo dnf install -y nodejs
 
# Install JSDoc globally
npm install -g jsdoc
```
 
---
 
### 2.6 Verify the Installation
 
```bash
jsdoc --version
# Expected output: JSDoc 4.x.x
```
 
---
 
### 2.7 Generating HTML Documentation
 
Once JSDoc is installed, point it at a source file or folder to produce an HTML documentation site:
 
```bash
# Single file
jsdoc src/utils.js
 
# Entire folder, recursively
jsdoc -r src/
 
# Specify output directory
jsdoc -r src/ -d docs/
```
 
The output is a self-contained HTML site written to `out/` by default, or to the path given with `-d`. Open `index.html` in a browser to browse the generated docs.
 
---
 
## 3. Core Syntax
 
A JSDoc comment opens with `/**` (double-star) and closes with `*/`. Only double-star comments are processed by JSDoc tooling — regular `/* */` block comments are ignored.
 
```js
/**
 * Short summary of the function.
 *
 * Longer description if needed — this can span
 * multiple lines.
 *
 * @param  {string} name - The user's name.
 * @returns {string}     The greeting message.
 *
 * @example
 * greet('Asha'); // 'Hello, Asha!'
 */
function greet(name) {
  return `Hello, ${name}!`;
}
```
 
The recommended tag order inside a block is: **description → `@param` → `@returns` → `@throws` → `@example`**. Keeping this order consistent makes comments easier to scan.
 
---
 
## 4. Tag Reference
 
| Tag | Purpose |
|---|---|
| `@description` | Adds a description to a function, class, or component. Storybook and IDE tooltips read this. |
| `@param {type} name` | Documents a function parameter — its type, name, and meaning. |
| `@returns {type}` | Documents the return value and its type. |
| `@throws {type}` | Documents exceptions the function may throw. |
| `@example` | Provides a usage example shown in generated docs and IDE hover panels. |
| `@typedef` | Defines a named type alias that can be reused across many signatures. |
| `@property` | Documents a property of a `@typedef` or `@class`. |
| `@callback` | Defines a named callback function type. |
| `@type {type}` | Declares the type of a variable or property. |
| `@class` | Marks a constructor function or class declaration. |
| `@default value` | Documents the default value of a parameter or property. |
| `@async` | Marks a function as asynchronous (returns a Promise). |
| `@deprecated` | Marks a method as deprecated and signals to IDEs to show a strikethrough. |
| `@see reference` | Links to related documentation, a URL, or another symbol. |
 
---
 
## 5. Usage and Patterns
 
The examples below build from simple to complex, covering the patterns that come up most often in real codebases.
 
---
 
### 5.1 Simple Functions
 
```js
/**
 * Adds two numbers.
 * @param  {number} a - First operand.
 * @param  {number} b - Second operand.
 * @returns {number} Their sum.
 * @example
 * add(2, 3); // 5
 */
function add(a, b) {
  return a + b;
}
```
 
---
 
### 5.2 Object Parameters
 
When a function accepts an object, document its properties using dotted `@param` names so IDEs can autocomplete nested fields:
 
```js
/**
 * Creates a new user record.
 * @param   {Object} user       - The user data.
 * @param   {string} user.name  - Full name.
 * @param   {number} user.age   - Age in years.
 * @returns {Object} The stored user object.
 */
function createUser(user) {
  return { name: user.name, age: user.age };
}
```
 
---
 
### 5.3 Multiple Return Types
 
Use a union type in `@returns` when a function may return more than one type:
 
```js
/**
 * Safely parses a JSON string.
 * @param   {string}       jsonString - The raw JSON string.
 * @returns {(Object|null)} Parsed object, or null on failure.
 */
function parseJSON(jsonString) {
  try   { return JSON.parse(jsonString); }
  catch { return null; }
}
```
 
---
 
### 5.4 Asynchronous Functions
 
```js
/**
 * Fetches JSON data from a remote API.
 * @param   {string}          url - The endpoint URL.
 * @returns {Promise<Object>}      Resolves to the response data.
 */
async function fetchData(url) {
  const response = await fetch(url);
  return response.json();
}
```
 
---
 
### 5.5 Classes and Methods
 
```js
/**
 * Represents a point in 2D space.
 * @class
 */
class Point {
  /**
   * Creates a point.
   * @param {number} x - The x-coordinate.
   * @param {number} y - The y-coordinate.
   */
  constructor(x, y) {
    this.x = x;
    this.y = y;
  }
 
  /**
   * Calculates the distance to another point.
   * @param   {Point}  point - The target point.
   * @returns {number}       Euclidean distance.
   */
  distanceTo(point) {
    return Math.sqrt(
      Math.pow(this.x - point.x, 2) +
      Math.pow(this.y - point.y, 2)
    );
  }
}
```
 
---
 
### 5.6 Callback Functions
 
Use `@callback` to name a callback type, then reference it in `@param` so callers get autocomplete on the callback signature:
 
```js
/**
 * @callback HttpCallback
 * @param {number} statusCode    - HTTP response code.
 * @param {string} statusMessage - HTTP response message.
 */
 
/**
 * Makes an HTTP request.
 * @param {string}       url      - Target URL.
 * @param {HttpCallback} callback - Called when the response arrives.
 */
function httpRequest(url, callback) {
  setTimeout(() => callback(200, 'OK'), 1000);
}
```
 
---
 
### 5.7 Reusable Types with `@typedef`
 
Defining a shape once with `@typedef` avoids repeating a long `@param` chain every time the shape is used:
 
```js
/**
 * @typedef  {Object}  UserConfig
 * @property {string}  name  - Display name.
 * @property {number}  age   - Age in years.
 * @property {boolean} admin - Admin rights flag.
 */
 
/**
 * @param   {UserConfig} config
 * @returns {string}
 */
function greetUser(config) {
  return `Hello, ${config.name}`;
}
```
 
---
 
### 5.8 Marking Deprecated Code
 
```js
/**
 * Returns a user by username.
 * @deprecated Since v2.0 — use getUserById() instead.
 * @param   {string} username
 * @returns {Object}
 */
function getUserByUsername(username) {
  // ...
}
```
 
IDEs render deprecated symbols with a strikethrough wherever they are used, making the deprecation impossible to miss.
 
---
 
## 6. Tooling Integration
 
### 6.1 ESLint — Enforcing JSDoc
 
`eslint-plugin-jsdoc` catches missing or incorrect JSDoc comments at lint time, turning the optional convention into an enforced contract:
 
```bash
npm install -D eslint-plugin-jsdoc
```
 
```js
// .eslintrc.js
module.exports = {
  plugins: ['jsdoc'],
  extends: ['plugin:jsdoc/recommended'],
};
```
 
The recommended rule set flags functions with no JSDoc block, mismatched `@param` names, and `@returns` tags that disagree with what the function actually returns.
 
---
 
### 6.2 TypeScript — Type Checking JS Files
 
TypeScript can type-check plain JavaScript files by reading JSDoc types — no `.ts` migration required. Add a `jsconfig.json` and enable `checkJs`:
 
```json
// jsconfig.json
{
  "compilerOptions": {
    "checkJs": true,
    "strict":  true
  },
  "include": ["src/**/*.js"]
}
```
 
With this in place, TypeScript reports errors when a value passed to a `@param {number}` argument is actually a string — matching the safety level of full TypeScript without rewriting any files.
 
---
 
### 6.3 Storybook — Auto-generated Component Docs
 
Storybook's Docs add-on reads JSDoc comments on React (and other framework) components and renders them directly on the component's documentation page — no extra configuration needed:
 
- The JSDoc `@description` above the component appears at the top of the Docs tab.
- `@param` descriptions for each prop appear as the **Description** column in the Props table.
- `@default` values appear in the **Default** column alongside TypeScript or PropTypes information.
```jsx
/**
 * Primary call-to-action button.
 * @param {Object}                props
 * @param {string}                props.label            - Button text.
 * @param {'primary'|'secondary'} props.variant          - Visual style.
 * @param {boolean}               [props.disabled=false] - Disables the button.
 */
function Button({ label, variant = 'primary', disabled = false }) {
  return (
    <button className={`btn btn-${variant}`} disabled={disabled}>
      {label}
    </button>
  );
}
 
export default Button;
```
 
This produces a fully-populated Storybook Docs page — description, interactive controls, and a typed props table — entirely from comments that already exist in the source file.
 
---
 
## 7. Advantages and Disadvantages
 
### 7.1 Advantages
 
| Advantage | Explanation |
|---|---|
| **No build step** | Comments work immediately in any editor — no compilation or extra tooling required. |
| **Strong IDE integration** | VS Code, WebStorm, and others read JSDoc natively for autocomplete and hover documentation. |
| **Documentation lives with code** | No separate doc files to go stale — comments move with the function during refactoring. |
| **Auto-generated HTML docs** | The `jsdoc` CLI produces a navigable HTML site from comments alone with a single command. |
| **Gradual adoption** | Document one function at a time — no all-or-nothing commitment across the codebase. |
| **Readable by non-developers** | Plain-English comments are accessible to product managers and technical writers. |
| **Works in legacy codebases** | Ideal for older JavaScript projects that cannot easily migrate to TypeScript. |
| **Standardized vocabulary** | Most JavaScript developers already recognize `@param`, `@returns`, and other common tags. |
 
---
 
### 7.2 Disadvantages
 
| Disadvantage | Explanation |
|---|---|
| **Verbose for complex types** | Union types, generics, and nested objects become unwieldy compared to native TypeScript syntax. |
| **No enforcement on its own** | The `jsdoc` CLI does not error on type mismatches — `checkJs` or `eslint-plugin-jsdoc` must be added separately. |
| **Comments can drift** | Nothing automatically updates a JSDoc comment when a function signature changes, unlike TypeScript. |
| **Limited advanced types** | Mapped types, conditional types, and complex generics are awkward or unsupported. |
| **Tooling fragmentation** | `jsdoc` CLI, the TypeScript parser, and ESLint plugins interpret tags slightly differently. |
| **Requires discipline** | No enforced contract — incorrect or incomplete JSDoc is not automatically caught without extra tooling. |
| **Can clutter source files** | Heavily documented functions can make source files visually noisy. |
| **Dated default output** | The default HTML theme looks dated — a third-party theme is usually needed for a modern look. |
 
---
 
## 8. Best Practices
 
- Follow a consistent tag order: description first, then `@param` entries, `@returns`, `@throws`, and finally `@example`.
- Use `@typedef` for repeated object shapes instead of rewriting the same `@param` chain in every function that uses the shape.
- Document the **"why"**, not just the "what" — the type signature already shows what parameters look like; the comment should explain intent and edge cases.
- Mark optional parameters and their defaults explicitly: `[paramName=defaultValue]`.
- Add `eslint-plugin-jsdoc` to enforce that comments exist and stay in sync with actual function signatures.
- Avoid over-documenting trivial code — a simple one-line getter rarely needs five tags.
- Use `@example` liberally on public APIs; it is typically the first thing a consumer reads.
- Prefer `@typedef` + `@property` over deeply nested `@param` chains for complex object arguments.
- Run `jsdoc -r src/ -d docs/` in CI so the published documentation site always reflects the current codebase.
- Pair with `checkJs` in `jsconfig.json` so TypeScript validates your JSDoc types without a full migration.
---
 
## 9. References
 
- [JSDoc Official Documentation](https://jsdoc.app/)
- [eslint-plugin-jsdoc — npm](https://www.npmjs.com/package/eslint-plugin-jsdoc)
- [TypeScript JSDoc Reference](https://www.typescriptlang.org/docs/handbook/jsdoc-supported-types.html)
- [A Guide to Storybook — dev.to](https://dev.to/austinwdigital/a-guide-to-storybook-ui-development-testing-and-documentation-3ogd)
- [Storybook Tutorials](https://storybook.js.org/tutorials/)
- [Chromatic Documentation](https://www.chromatic.com/docs/)
- [Node.js Official Site](https://nodejs.org)