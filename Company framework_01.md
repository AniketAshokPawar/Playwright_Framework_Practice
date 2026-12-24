# Playwright Framework Architecture - Company Project Analysis

## Overview

Based on the Playwright configuration and project structure, the company is using a **Hybrid Playwright Automation Framework**.

The framework is built using:

- Playwright Test Runner
- Page Object Model (POM)
- Custom Fixtures
- Allure Reporting
- Environment-based execution
- Custom Playwright wrapper
- User pool management
- AWS region handling

---

# 1. Core Framework: Playwright Test Runner

## Technology Used

```
@playwright/test
```

Example:

```
@playwright/test v1.59.0
```

Playwright Test is the official testing framework provided by Microsoft.

It handles:

- Test execution
- Browser management
- Assertions
- Fixtures
- Parallel execution
- Retries
- Screenshots
- Videos
- Trace viewer

Example:

```typescript
import { test, expect } from '@playwright/test';

test("Login Test", async ({ page }) => {

    await page.goto("/login");

    await expect(page).toHaveTitle("Application");

});
```

Framework base:

```
Playwright Test Runner
```

---

# Question 1: How `@playwright/test` is Used in Our Framework

## 🎯 Main Question
**"Explain how `@playwright/test` is used in this framework. Show me the actual files/classes where Playwright Test Runner is configured and used."**

---

## 📚 Core Concept

### What is `@playwright/test`?

`@playwright/test` is Playwright's **built-in test runner**. It's the engine that:
- ✅ Runs our tests
- ✅ Provides `test` and `expect` functions
- ✅ Manages browser lifecycles
- ✅ Handles fixtures (like `page`, `context`, `browser`)
- ✅ Generates test reports

**Think of it as:** Playwright's Testing Library = Test Runner + Assertion Library + Browser Control

---

## 🔍 Implementation in Our Framework

### 1. Installation 📦

**File:** `package.json`

```json
{
  "name": "playwright",
  "dependencies": {
    "@playwright/test": "^1.40.0"  // ← Playwright Test Runner package
  }
}
```

When you run `npm install`, this package gets installed in `node_modules`.

---

### 2. Configuration ⚙️

**File:** `playwright.config.js`

This is the **main configuration file** where Playwright Test Runner behavior is defined:

```javascript
const { defineConfig } = require('@playwright/test'); // ← Import from Playwright

module.exports = defineConfig({
  // Test Directory
  testDir: './tests',              // All test specs are located here
  
  // Timeouts
  timeout: 900000,                 // 15 minutes per test (NX is slow)
  
  // Execution Mode
  workers: 1,                      // Run 1 test at a time (sequential)
  fullyParallel: false,            // No parallel execution
  
  // Assertions
  expect: {
    timeout: 15000,                // 15 seconds for expect() assertions
  },
  
  // Browser Configuration
  use: {
    viewport: { width: 1920, height: 1080 },
    ignoreHTTPSErrors: true,
    browserName: 'chromium',
  },
  
  // Reporting
  reporter: [
    ['list'],                      // Console output
    ['allure-playwright'],         // Allure reports
  ],
  
  // Global teardown
  globalTeardown: './globalTeardown.js',
});
```

#### Key Configuration Settings

| Setting | Value | Purpose |
|---------|-------|---------|
| `testDir` | `./tests` | Where test spec files are located |
| `workers` | `1` | Sequential execution (no parallel tests) |
| `test timeout` | `900000` ms (15 min) | Long timeout for slow NX cloud operations |
| `action timeout` | `60000` ms (1 min) | action timeout for slow NX cloud operations |
| `navigation timeout` | `120000` ms (2 min) | navigation timeout for slow NX cloud operations |
| `expect.timeout` | `15000` ms (15 sec) | Max wait time for assertions |
| `fullyParallel` | `false` | Tests run one-by-one |
| `reporter` | `['list', 'allure-playwright']` | Console + Allure reporting |

---

### 3. Custom Wrapper Layer 🎁

**File:** `tests/base-test.js`

Our framework **doesn't use `@playwright/test` directly**. Instead, we **wrap it** with custom functionality:

```javascript
// Step 1: Import Playwright Test Runner
const base = require('@playwright/test');

// Step 2: Configure serial execution mode
base.test.describe.configure({ mode: 'serial' });

// Step 3: Import Page Objects
const { LoginPage, ProjectsPage, ThreeDAuthorPage } = require('../page-objects');

// Step 4: Extend Playwright's test with custom fixtures
const test = base.test.extend({
  
  // Custom fixture: loginPage (auto-injected)
  loginPage: async ({ page }, use) => {
    await use(new LoginPage(page));
  },
  
  // Custom fixture: projectsPage (auto-injected)
  projectsPage: async ({ page }, use) => {
    await use(new ProjectsPage(page));
  },
  
  // Custom fixture: threeDAuthor (auto-injected)
  threeDAuthor: async ({ page }, use) => {
    await use(new ThreeDAuthorPage(page));
  },
  
  // Custom fixture: testConstantInitializer (auto-runs)
  testConstantInitializer: [async ({ }, use, testInfo) => {
    // Extract testId and testName from test title
    const titleParts = testInfo.title.split(' - ');
    const testId = titleParts[0]?.trim() || 'unknown';
    const testName = titleParts.slice(1).join(' - ').trim();
    
    testConstant.jsonId = testId;
    testConstant.testName = testName;
    
    await use(); // Run the test
    
    // Cleanup
    testConstant.jsonId = '';
    testConstant.testName = '';
  }, { auto: true }], // ← auto: true means runs automatically
  
  // Custom fixture: artifactCollector (auto-runs)
  artifactCollector: [async ({ }, use, testInfo) => {
    await use(); // Run the test
    
    // After test completes, attach artifacts if failed
    if (testInfo.status !== testInfo.expectedStatus) {
      // Attach screenshot
      // Attach video
      // Attach Atlas session data
    }
  }, { auto: true }],
  
  // Custom fixture: failureScreenshot (auto-runs)
  failureScreenshot: [async ({ page }, use, testInfo) => {
    await use(); // Run the test
    
    // Capture screenshot if test failed
    if (testInfo.status !== testInfo.expectedStatus) {
      const screenshot = await page.screenshot({ fullPage: true });
      testInfo.failureScreenshot = screenshot;
    }
  }, { auto: true }],
});

// Step 5: Pass through Playwright's expect
const expect = base.expect;

// Step 6: Export wrapped versions
module.exports = { test, expect };
```

#### Why Wrap Playwright?

| Reason | Benefit |
|--------|---------|
| **Pre-instantiated Page Objects** | Tests get `loginPage`, `threeDAuthor` automatically |
| **Auto test metadata** | Extracts testId/testName from test title |
| **Auto artifact collection** | Screenshots, videos, session data attached on failure |
| **Custom cursor overlay** | Visual test execution indicator |
| **User pool management** | Dynamic user allocation for parallel tests |

---

### 4. Usage in Test Files 🧪

**File:** `tests/3DAuthor/3D008_HoleCommand/3D008_01_CreateHole/3D035012.spec.js`

```javascript
// Import test and expect from base-test (NOT @playwright/test)
const { test, expect } = require('../../../base-test');

// Import additional Page Objects as needed
const { HolePage } = require('../../../../page-objects/3DAuthor');
const { MODEL_COORDINATES } = require('../../../../testData/coordinates/model-coordinates');

const testId = '3D035012';
const testName = 'Validate Simple hole Creation with Hole extent as through body';

test.describe('3D008_HoleCommand - Create Simple Hole', () => {
  
  test(`${testId} - ${testName}`, { tag: ['@basic'] }, 
    async ({ page, loginPage, projectsPage, threeDAuthor }) => {
    //      ↑       ↑           ↑               ↑
    //   Built-in  Custom      Custom          Custom
    //   fixture   fixture     fixture         fixture
    
    // Instantiate feature-specific page objects
    const holePage = new HolePage(page, threeDAuthor);
    
    await test.step('Step 1: Login to NX Designcenter', async () => {
      await loginPage.performLogin(); // ← Using custom fixture
    });
    
    const projectName = '3D008_HoleCommand';
    const fileName = 'CreateHoleTestFile.prt';
    
    await test.step('Step 2: Open file in 3D Author', async () => {
      await threeDAuthor.openFileIn3DAuthor({ // ← Using custom fixture
        projectName,
        fileName,
        replace: false,
        source: 'file',
      });
    });
    
    await test.step('Step 3: Click Hole Command', async () => {
      await threeDAuthor.clickHoleCommand({}, {});
    });
    
    const holePosition = ['CreateHoleTest_VerticalPlanarFace'];
    const holeType = 'Simple';
    const parametersAndValues = { Extent: 'Through Body' };
    
    await test.step('Step 4: Execute Hole Command', async () => {
      await holePage.executeHoleCommand({
        createHole: true,
        locationType: 'Select Point',
        holePosition,
        holeType,
        parametersAndValues,
      }, {});
    });
    
    const expectedModelState = MODEL_COORDINATES.CreateHoleTest_SimpleHoleWithThroughBody;
    
    await test.step('Step 5: Assert model state', async () => {
      await threeDAuthor.assertModel({
        assertArray: expectedModelState,
      }, {});
    });
  });
});
```

---

## 📊 Complete Architecture Flow

```
┌─────────────────────────────────────────────────────────────┐
│  @playwright/test (npm package)                             │
│  - Test Runner                                              │
│  - test() function                                          │
│  - expect() assertions                                      │
│  - Fixtures (page, context, browser)                        │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ↓
┌─────────────────────────────────────────────────────────────┐
│  playwright.config.js                                       │
│  - testDir: './tests'                                       │
│  - timeout: 900000                                          │
│  - workers: 1                                               │
│  - reporter: ['list', 'allure-playwright']                  │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ↓
┌─────────────────────────────────────────────────────────────┐
│  tests/base-test.js (Wrapper)                               │
│  - base = require('@playwright/test')                       │
│  - test = base.test.extend({ custom fixtures })             │
│  - Custom fixtures:                                         │
│    • loginPage                                              │
│    • projectsPage                                           │
│    • threeDAuthor                                           │
│    • testConstantInitializer (auto)                         │
│    • artifactCollector (auto)                               │
│    • failureScreenshot (auto)                               │
│  - module.exports = { test, expect }                        │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ↓
┌─────────────────────────────────────────────────────────────┐
│  tests/**/*.spec.js                                         │
│  - const { test, expect } = require('../base-test')         │
│  - test('...', async ({ page, loginPage, threeDAuthor }))  │
│  - Pre-instantiated page objects ready to use               │
└─────────────────────────────────────────────────────────────┘
```

---

## 🎤 Interview Answer (30-Second Script)

**Interviewer:** *"Explain how `@playwright/test` is used in your framework."*

**Your Answer:**

> "In our framework, **`@playwright/test` is the core test runner** from Playwright. It provides the test execution engine, fixtures, and assertions.
> 
> We **configure it in `playwright.config.js`** where we set the test directory, timeouts (15 minutes for slow NX operations), sequential execution with 1 worker, browser settings, and reporters like Allure.
> 
> But we **don't use it directly** in test files. Instead, we have **`base-test.js`** which **wraps** `@playwright/test` and **extends it with custom fixtures** like `loginPage`, `projectsPage`, and `threeDAuthor`. These fixtures are **pre-instantiated Page Objects** that are automatically available to every test.
> 
> So when I write a test, I import `test` and `expect` from `base-test.js`, and through the test function's parameters, I automatically get access to these page objects:
> 
> ```javascript
> test('my test', async ({ page, loginPage, threeDAuthor }) => {
>   // Page objects are ready to use - no manual instantiation needed
>   await loginPage.performLogin();
>   await threeDAuthor.openFileIn3DAuthor({ ... });
> });
> ```
> 
> This approach ensures **consistent setup across all tests**, **cleaner test code**, and **automatic artifact collection** like screenshots and videos on failures."

---

## ✅ Key Files Summary

| File | Purpose | Key Concept |
|------|---------|-------------|
| `package.json` | Installs `@playwright/test` | Dependency declaration |
| `playwright.config.js` | Configures Playwright Test Runner | testDir, timeout, workers, reporters |
| `tests/base-test.js` | Wraps & extends Playwright | Custom fixtures (page objects) |
| `tests/**/*.spec.js` | Test files | Import from `base-test.js`, use fixtures |

---

## 🔥 Practice Questions

### Q1: What is `@playwright/test` in one sentence?
**Answer:** "It's Playwright's built-in test runner that provides test execution, fixtures, assertions, and browser control."

---

### Q2: Where is Playwright Test Runner configured?
**Answer:** "In `playwright.config.js` where we set testDir, timeout, workers, browser settings, and reporters."

---

### Q3: Do tests import from `@playwright/test` directly?
**Answer:** "No, they import from `base-test.js` which wraps `@playwright/test` and extends it with custom fixtures like pre-instantiated page objects."

---

### Q4: What are custom fixtures in our framework?
**Answer:** "Custom fixtures are pre-created page objects like `loginPage`, `projectsPage`, and `threeDAuthor` that are automatically available in test functions through dependency injection. We also have auto fixtures like `testConstantInitializer`, `artifactCollector`, and `failureScreenshot` that run automatically."

---

### Q5: Why does our framework wrap `@playwright/test` instead of using it directly?
**Answer:** "To provide:
1. **Pre-instantiated Page Objects** - automatic dependency injection
2. **Auto test metadata extraction** - testId/testName from test title
3. **Auto artifact collection** - screenshots, videos on failure
4. **Custom setup/teardown** - user pool management, auth state handling
5. **Consistent test structure** - all tests follow the same pattern"

---
# How the Framework Extends Playwright

| What the framework does | Where it’s implemented |
|---|---|
| **Adds page-object fixtures.** The base test creates `loginPage`, `projectsPage`, and `threeDAuthor` so a spec can request them as test arguments. | [base-test.js, lines 43–44 and 229–239](tests/base-test.js#L43-L44). The tagged [spec, lines 10–17](tests/2DAuthor/2DFT0020_CreateDrawingCommand/2DFT000004.spec.js#L10-L17) imports this custom `test` and requests those fixtures. |
| **Extracts test ID and name from the test title.** It puts them in shared test constants for other code to use. | [base-test.js, lines 46–60](tests/base-test.js#L46-L60). The spec title uses the `testId - testName` format at [line 17](tests/2DAuthor/2DFT0020_CreateDrawingCommand/2DFT000004.spec.js#L17). Separately, the progress reporter reads `@testId`, owner, author, and title from the spec’s comments in [test-progress-reporter.js, lines 267–304](reporters/test-progress-reporter.js#L267-L304). |
| **Captures and attaches failure artifacts.** A fixture takes a screenshot; another attaches screenshots and videos to the test result when the test fails (or all-artifact capture is enabled). | [base-test.js, lines 90–140](tests/base-test.js#L90-L140) and [lines 184–220, 254–273](tests/base-test.js#L184-L220). The capture policy is also configured in [playwright.config.js, lines 458–462](playwright.config.js#L458-L462). |
| **Sends results to Allure and other reporters.** | Reporter setup is in [playwright.config.js, lines 393–414](playwright.config.js#L393-L414). The Allure results directory is `allure-results`. |
| **Handles authentication and cleanup.** The login flow supports user-pool users and reuse of folder-level saved authentication. Global teardown frees an active user and cleans up the session, unless persistent-auth mode is enabled. | [login.page.js, lines 260–394](page-objects/login.page.js#L260-L394), [globalTeardown.js, lines 18–40](globalTeardown.js#L18-L40), and its configuration at [playwright.config.js, line 151](playwright.config.js#L151). |

> The framework extends Playwright’s `test` with custom fixtures and exports it for specs to use. It does not replace the entire Playwright API; `expect` is exported directly from Playwright. Also, conventions such as using `test.step()` are followed by specs but are not automatically enforced by this wrapper.


## 💡 Key Takeaways

1. ✅ **`@playwright/test`** is the test runner (installed via npm)
2. ✅ **`playwright.config.js`** configures how tests run
3. ✅ **`base-test.js`** wraps Playwright with custom fixtures
4. ✅ **Test files** import from `base-test.js`, get page objects automatically
5. ✅ **Custom fixtures** = pre-instantiated page objects + auto setup/teardown
6. ✅ **Auto fixtures** run automatically without being declared in test parameters

---

## 📌 Common Interview Follow-ups

**Q:** "What happens if I want to add a new page object fixture?"

**A:** "I would add it to `base-test.js`:
```javascript
const test = base.test.extend({
  // Existing fixtures...
  
  // New fixture
  myNewPage: async ({ page }, use) => {
    await use(new MyNewPage(page));
  },
});
```
Then it's automatically available in all tests:
```javascript
test('my test', async ({ myNewPage }) => {
  await myNewPage.doSomething();
});
```
"

---

# 2. Design Pattern: Page Object Model (POM)

The project follows the **Page Object Model design pattern**.

## Why POM?

POM separates:

- Test logic
- Page locators
- Page actions

This improves:

- Code reusability
- Maintainability
- Readability
- Easy updates when UI changes

---

## Typical Structure

```
project

├── tests
│   └── login.spec.ts
│
├── page-objects
│   └── LoginPage.ts
│
├── fixtures
│   └── base-test.ts
│
├── utils
│
├── config
│
└── playwright.config.ts
```

---

## Example Page Object

LoginPage.ts

```typescript
export class LoginPage {

constructor(private page){}


username = this.page.getByLabel("Username");

password = this.page.getByLabel("Password");


async login(username,password){

await this.username.fill(username);

await this.password.fill(password);

}

}
```

---

## Test File

login.spec.ts

```typescript
test("Login Test", async({page})=>{

const loginPage = new LoginPage(page);

await loginPage.login(
"admin",
"password"
);

});
```

---

# Question 2: Page Object Model (POM) in Our Framework

## 🎯 Main Question
**"Show me how POM is implemented in our framework. Pick one real test and trace it from the test file to its Page Object and then to the locators/actions."**

---

## 📚 What is Page Object Model?

POM is a **design pattern** that separates:
1. **Test Logic** → What to test (test files)
2. **Page Locators** → Where elements are (locator files)
3. **Page Actions** → How to interact (page object methods)

### Why Use POM?

| Benefit | Description |
|---------|-------------|
| **Reusability** | Write once, use in multiple tests |
| **Maintainability** | UI changes? Update one locator file, not 50 tests |
| **Readability** | Tests read like plain English |
| **Single Source of Truth** | One place for each locator/action |

---

## 🏗️ POM Architecture in Our Framework

```
┌─────────────────────────────────────────────────────────────┐
│  Test File (tests/**/*.spec.js)                             │
│  - Test logic only                                          │
│  - Calls page object methods                                │
│  - Contains NO locators or Playwright actions               │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ↓ uses
┌─────────────────────────────────────────────────────────────┐
│  Page Object (page-objects/**/*.page.js)                    │
│  - Contains methods (actions)                               │
│  - Uses locators from locator files                         │
│  - Encapsulates business logic                              │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ↓ uses
┌─────────────────────────────────────────────────────────────┐
│  Locator File (page-objects/locators/**/*.locators.js)      │
│  - Contains ALL selectors                                   │
│  - Single source of truth for element locations             │
│  - Wrapped with guardLocators() for safety                  │
└─────────────────────────────────────────────────────────────┘
```

---

## 📁 Actual Folder Structure

```
dxne-test-suite-pw/
├── tests/                           # Test specs
│   ├── 3DAuthor/
│   │   ├── 3D008_HoleCommand/
│   │   │   └── 3D008_01_CreateHole/
│   │   │       └── 3D035012.spec.js  ← TEST FILE
│   │   ├── 3D004_SketchCommand/
│   │   ├── 3D005_ExtrudeCommand/
│   │   └── ...
│   ├── 2DAuthor/
│   ├── Assembly/
│   └── base-test.js                 # Base fixtures
│
├── page-objects/                    # Page Objects
│   ├── index.js                     # Central exports
│   ├── base/
│   │   └── BasePage.js             # Base class for all POs
│   ├── 3DAuthor/
│   │   ├── index.js
│   │   ├── 3DAuthor.page.js        # Main 3D Author PO
│   │   ├── hole.page.js            ← PAGE OBJECT (Hole feature)
│   │   ├── sketch.page.js
│   │   ├── extrude.page.js
│   │   └── ... (70+ page objects)
│   ├── 2DAuthor/
│   ├── locators/                   # Locator files
│   │   ├── locator-guard.js        # Locator safety wrapper
│   │   ├── hole.locators.js        ← LOCATORS (Hole selectors)
│   │   ├── sketch.locators.js
│   │   ├── login.locators.js
│   │   └── ... (85+ locator files)
│   ├── login.page.js               # Login PO
│   ├── projects.page.js            # Projects PO
│   └── common.page.js              # Common utilities
│
└── testData/
    └── coordinates/
        └── model-coordinates.js    # Expected model states
```

---

## 🔍 Real Example: Complete Flow Trace

Let's trace **Test 3D035012** (Create Simple Hole) from test → page object → locators → browser.

---

### 1️⃣ Test File: `tests/.../3D035012.spec.js`

```javascript
/**
 * Test: 3D035012
 * Title: Validate Simple hole Creation with Hole extent as through body
 * @testId  3D035012
 * @module  3D008_HoleCommand
 */

// Import test and expect from base-test
const { test, expect } = require('../../../base-test');

// Import feature-specific page object
const { HolePage } = require('../../../../page-objects/3DAuthor');

// Import test data
const { MODEL_COORDINATES } = require('../../../../testData/coordinates/model-coordinates');

const testId = '3D035012';
const testName = 'Validate Simple hole Creation with Hole extent as through body';

test.describe('3D008_HoleCommand - Create Simple Hole', () => {
  
  test(`${testId} - ${testName}`, { tag: ['@basic'] }, 
    async ({ page, loginPage, projectsPage, threeDAuthor }) => {
    //      ↑       ↑           ↑               ↑
    //   Built-in  Custom      Custom          Custom
    //   fixture   fixture     fixture         fixture
    
    // Instantiate feature-specific page object
    const holePage = new HolePage(page, threeDAuthor);
    //    ↑ Create HolePage instance
    
    // ─────────────────────────────────────────────────────────────
    // STEP 1: Login
    // ─────────────────────────────────────────────────────────────
    await test.step('Step 1: Login to NX Designcenter', async () => {
      await loginPage.performLogin();  // ← Calls LoginPage method
    });
    
    // ─────────────────────────────────────────────────────────────
    // STEP 2: Open File
    // ─────────────────────────────────────────────────────────────
    const projectName = '3D008_HoleCommand';
    const fileName = 'CreateHoleTestFile.prt';
    
    await test.step('Step 2: Open file in 3D Author', async () => {
      await threeDAuthor.openFileIn3DAuthor({  // ← Calls ThreeDAuthorPage method
        projectName,
        fileName,
        replace: false,
        source: 'file',
      });
    });
    
    // ─────────────────────────────────────────────────────────────
    // STEP 3: Click Hole Command
    // ─────────────────────────────────────────────────────────────
    await test.step('Step 3: Click Hole Command', async () => {
      await threeDAuthor.clickHoleCommand({}, {});  // ← Calls ThreeDAuthorPage method
    });
    
    // ─────────────────────────────────────────────────────────────
    // STEP 4: Execute Hole Command
    // ─────────────────────────────────────────────────────────────
    const holePosition = ['CreateHoleTest_VerticalPlanarFace'];
    const holeType = 'Simple';
    const parametersAndValues = { Extent: 'Through Body' };
    
    await test.step('Step 4: Execute Hole Command', async () => {
      await holePage.executeHoleCommand({  // ← Calls HolePage method
        createHole: true,
        locationType: 'Select Point',
        holePosition,
        holeType,
        pressEnterKey: true,
        parametersAndValues,
      }, {});
    });
    
    // ─────────────────────────────────────────────────────────────
    // STEP 5: Assert Model State
    // ─────────────────────────────────────────────────────────────
    const expectedModelState = MODEL_COORDINATES.CreateHoleTest_SimpleHoleWithThroughBody;
    
    await test.step('Step 5: Assert model state', async () => {
      await threeDAuthor.assertModel({  // ← Calls ThreeDAuthorPage method
        assertArray: expectedModelState,
      }, {});
    });
  });
});
```

**Key Points:**
- ✅ Test contains **ZERO** locators
- ✅ Test contains **ZERO** `.click()`, `.fill()`, `.press()` actions
- ✅ Test only calls **page object methods**
- ✅ Test reads like plain English

---

### 2️⃣ Page Object: `page-objects/3DAuthor/hole.page.js`

```javascript
/**
 * Hole Page Object
 * @zelxFile zelx-testsuite/test/page-objects/3DAuthor/hole.js
 * Playwright port of hole.js
 */
const { expect } = require('@playwright/test');
const { BasePage } = require('../base');
const { HOLE_LOCATORS } = require('../locators/hole.locators');  // ← Import locators
const testConstant = require('../../testData/test-constant');

class HolePage extends BasePage {  // ← Extends BasePage
  /**
   * @param {import('@playwright/test').Page} page
   * @param {import('./3DAuthor.page').ThreeDAuthorPage} threeDAuthorPage
   */
  constructor(page, threeDAuthorPage) {
    super(page);  // ← Gives access to this.page
    this.threeDAuthorPage = threeDAuthorPage;  // ← Reference to main 3D Author PO
  }

  // ═══════════════════════════════════════════════════════════════════
  // LOCATORS / GETTERS
  // ═══════════════════════════════════════════════════════════════════
  // These are getter properties that return Playwright locators
  // They use selectors from HOLE_LOCATORS

  /** Hole command button in ribbon */
  get holeButton() { 
    return this.page.locator(HOLE_LOCATORS.holeButton); 
  }
  
  /** Hole dialog title */
  get holeDialog() { 
    return this.page.locator(HOLE_LOCATORS.holeDialog); 
  }
  
  /** Hole type dropdown field */
  get holetypeField() { 
    return this.page.locator(HOLE_LOCATORS.holetypeField); 
  }
  
  /** Hole type dropdown toggle */
  get holeTypeDropdown() { 
    return this.page.locator(HOLE_LOCATORS.holeTypeDropdown).first(); 
  }
  
  /** Simple hole diameter input */
  get holeDiameter_Simple() { 
    return this.page.locator(HOLE_LOCATORS.holeDiameter_Simple); 
  }
  
  /** Simple hole diameter unit */
  get holeDiameterUnit_Simple() { 
    return this.page.locator(HOLE_LOCATORS.holeDiameterUnit_Simple); 
  }
  
  /** Limit section (extent settings) */
  get limitSection() { 
    return this.page.locator(HOLE_LOCATORS.limitSection); 
  }
  
  /** Extent field (Through Body, Value, Until Selected, etc.) */
  get limitSection_ExtentField() { 
    return this.page.locator(HOLE_LOCATORS.limitSection_ExtentField); 
  }
  
  /** Extent dropdown toggle */
  get limitSection_ExtentDropDown() { 
    return this.page.locator(HOLE_LOCATORS.limitSection_ExtentDropDown).first(); 
  }
  
  /** Hole position status (asterisk indicator) */
  get holePositionStatus() { 
    return this.page.locator(HOLE_LOCATORS.holePositionStatus).filter({ visible: true }); 
  }
  
  // ... 50+ more locator getters

  // ═══════════════════════════════════════════════════════════════════
  // METHODS / ACTIONS
  // ═══════════════════════════════════════════════════════════════════
  
  /**
   * @zelxMethod executeHoleCommand
   * @zelxFile zelx-testsuite/test/page-objects/3DAuthor/hole.js
   * @description Executes the complete hole creation workflow
   * @param {object} infoObject - Configuration object
   * @param {object} outputResponse - Passthrough response object
   * @returns {Promise<object>} outputResponse
   */
  async executeHoleCommand(infoObject, outputResponse) {
    const {
      createHole,
      locationType,
      holePosition,
      holeType,
      pressEnterKey,
      parametersAndValues,
    } = infoObject;
    
    console.log('Executing hole command with parameters:', infoObject);
    
    // Wait for dialog to appear
    await this.holeDialog.waitFor({ state: 'visible', timeout: 10000 });
    
    // Select hole type if specified
    if (holeType) {
      await this.selectHoleType(holeType);  // ← Calls another method
    }
    
    // Select hole position (coordinates from MODEL_COORDINATES)
    if (holePosition && holePosition.length > 0) {
      await this.selectHolePosition(holePosition);  // ← Calls another method
    }
    
    // Set hole parameters (diameter, extent, etc.)
    if (parametersAndValues) {
      await this.setHoleParameters(parametersAndValues);  // ← Calls another method
    }
    
    // Press Enter if specified
    if (pressEnterKey) {
      await this.page.keyboard.press('Enter');
    }
    
    // Create the hole
    if (createHole) {
      await this.threeDAuthorPage.dialogOkButton.click();
      await this.page.waitForTimeout(1000);
    }
    
    return outputResponse;
  }
  
  /**
   * @description Selects hole type from dropdown
   * @param {string} holeType - 'Simple', 'Counterbore', 'Countersink', 'Tapered', 'Threaded'
   */
  async selectHoleType(holeType) {
    await this.holeTypeDropdown.waitFor({ state: 'visible' });
    await this.holeTypeDropdown.click();
    
    const option = this.page.getByRole('option', { name: holeType, exact: true });
    await option.waitFor({ state: 'visible' });
    await option.click();
    
    await this.page.waitForTimeout(500);
  }
  
  /**
   * @description Selects hole position on model
   * @param {Array<string>} positions - Array of coordinate keys from MODEL_COORDINATES
   */
  async selectHolePosition(positions) {
    for (const coordKey of positions) {
      await this.threeDAuthorPage.clickCanvasXYZ({
        objectSelection: coordKey,
      }, {});
    }
  }
  
  /**
   * @description Sets hole parameters (extent, diameter, etc.)
   * @param {object} params - Key-value pairs of parameter names and values
   */
  async setHoleParameters(params) {
    for (const [paramName, paramValue] of Object.entries(params)) {
      if (paramName === 'Extent') {
        await this.setExtent(paramValue);
      } else if (paramName === 'Diameter') {
        await this.holeDiameter_Simple.fill(String(paramValue));
      }
      // ... handle other parameters
    }
  }
  
  /**
   * @description Sets hole extent (Through Body, Value, Until Selected, etc.)
   * @param {string} extentType - Extent type to select
   */
  async setExtent(extentType) {
    await this.limitSection_ExtentDropDown.waitFor({ state: 'visible' });
    await this.limitSection_ExtentDropDown.click();
    
    const option = this.page.getByRole('option', { name: extentType, exact: true });
    await option.waitFor({ state: 'visible' });
    await option.click();
    
    await this.page.waitForTimeout(500);
  }
  
  // ... 20+ more methods
}

module.exports = { HolePage };
```

**Key Points:**
- ✅ Extends `BasePage` to get `this.page`
- ✅ Imports locators from `HOLE_LOCATORS`
- ✅ Locators defined as **getter properties**
- ✅ Methods contain **business logic** (how to create a hole)
- ✅ Methods use locators, **not raw selectors**

---

### 3️⃣ Locators File: `page-objects/locators/hole.locators.js`

```javascript
/**
 * Hole Command Locators
 * Selectors for Hole command and hole-related operations
 * Cross-referenced against zelx-testsuite/test/page-objects/3DAuthor/hole.js
 */
const { guardLocators } = require('./locator-guard');  // ← Import safety guard

const HOLE_LOCATORS = {
  // ─── Hole Command Button ───────────────────────────────────────
  holeCommand: '[button-id="Command_Hole"]',
  holeButton: '[button-id="Command_Hole"]',
  
  // ─── Hole Dialog ───────────────────────────────────────────────
  holeDialog: 'div.sw-popup-contentContainer div.aw-panel-caption',
  
  // ─── Hole Type ─────────────────────────────────────────────────
  holeTypeField: '[aria-label="Type"]',
  holetypeField: '[aria-label="Type"]',
  holeTypeDropdown: '//span[contains(text(),"Type")]//following-sibling::div//child::div[@class="sw-widget-iconContainer"]',
  
  // ─── Sizing Method ─────────────────────────────────────────────
  sizingMethodField: '[aria-label="Sizing Method"]',
  sizingMethodDropdown: '//span[contains(text(),"Sizing Method")]//following-sibling::div//child::div[@class="sw-widget-iconContainer"]',
  
  // ─── Point Selection ───────────────────────────────────────────
  specifyPointField: 'button[id=".HolePosition.Point.SelectPoint"]',
  createPointButton: 'button:has(span[icon-id="SVG_Hole-Sketch"])',
  projectPointOntoTargetCheckbox: 'input[data-locator="Project point onto target"]',
  
  // ─── Position Status ───────────────────────────────────────────
  holePositionStatus: 'button[id=".HolePosition.Point.SelectPoint"] span[icon-id="asterisk"]',
  
  // ─── Hole Diameter (Simple) ────────────────────────────────────
  holeDiameterSimple: 'div[id=".GeneralSimpleHoleDiameter"] input',
  holeDiameter_Simple: 'div[id=".GeneralSimpleHoleDiameter"] input',
  holeDiameterUnitSimple: 'div[id=".GeneralSimpleHoleDiameter"] div.units',
  holeDiameterUnit_Simple: 'div[id=".GeneralSimpleHoleDiameter"] div.units',
  
  // ─── Extent Settings ───────────────────────────────────────────
  limitSection: 'div[id=".Limit"]',
  limitSectionExpandCollapseBtn: 'div[id=".Limit"] button.sectionHeader',
  limitSection_ExtentField: '[aria-label="Extent"]',
  limitSection_ExtentDropDown: '//span[contains(text(),"Extent")]//following-sibling::div//child::div[@class="sw-widget-iconContainer"]',
  limitSection_holeDepth_Simple: 'div[id=".GeneralSimpleHoleDepth"] input',
  
  // ─── Counterbore Settings ──────────────────────────────────────
  holeDiameter_CounterBore: 'div[id=".GeneralCounterboreHoleDiameter"] input',
  holeDiameterUnit_CounterBore: 'div[id=".GeneralCounterboreHoleDiameter"] div.units',
  counterBoreDiameter: 'div[id=".CounterboreDiameter"] input',
  counterBoreDiameterUnit: 'div[id=".CounterboreDiameter"] div.units',
  
  // ─── Countersink Settings ──────────────────────────────────────
  holeDiameter_CounterSunk: 'div[id=".GeneralCountersinkHoleDiameter"] input',
  holeDiameterUnit_CounterSunk: 'div[id=".GeneralCountersinkHoleDiameter"] div.units',
  counterSunkDiameter: 'div[id=".CountersinkDiameter"] input',
  
  // ─── Tapered Settings ──────────────────────────────────────────
  holeDiameter_Tapered: 'div[id=".GeneralTaperedHoleDiameter"] input',
  holeDiameterUnit_Tapered: 'div[id=".GeneralTaperedHoleDiameter"] div.units',
  taperAngle: 'div[id=".TaperAngle"] input',
  
  // ─── Thread Settings ───────────────────────────────────────────
  threadSizeDropDown: '//span[contains(text(),"Thread Size")]//following-sibling::div//child::div[@class="sw-widget-iconContainer"]',
  threadSizeField: '[aria-label="Thread Size"]',
  threadStandardDropDown: '//span[contains(text(),"Thread Standard")]//following-sibling::div//child::div[@class="sw-widget-iconContainer"]',
  threadStandardField: '[aria-label="Thread Standard"]',
  
  // ─── Dynamic Locators (Functions) ──────────────────────────────
  resizeDialogValueLocator: (resizeLable) => 
    `//div[text()='${resizeLable}']//following::input[@type='text'][1]`,
  
  threadStandardOptions: (standard) => 
    `//div[@role='option']//div[text()='${standard}']`,
  
  threadSizeOptions: (size) => 
    `//div[@role='option']//div[text()='${size}']`,
  
  // ... 50+ more locators
};

// ⚠️ IMPORTANT: Wrap with guardLocators for runtime safety
// Throws error if accessing undefined locator key (catches typos)
module.exports = { 
  HOLE_LOCATORS: guardLocators(HOLE_LOCATORS, 'HOLE_LOCATORS') 
};
```

**Key Points:**
- ✅ **Single source of truth** for all hole-related selectors
- ✅ Organized by section (dialog, type, extent, etc.)
- ✅ Contains **static** and **dynamic** (function) locators
- ✅ Wrapped with `guardLocators()` for safety (catches typos)
- ✅ Cross-referenced with original zelx-testsuite

---

## 🔄 Complete Flow: Test → Page Object → Locators → Browser

```
┌─────────────────────────────────────────────────────────────────┐
│ 1. TEST FILE: 3D035012.spec.js                                  │
│    await holePage.executeHoleCommand({                          │
│      holeType: 'Simple',                                        │
│      holePosition: ['CreateHoleTest_VerticalPlanarFace'],       │
│      parametersAndValues: { Extent: 'Through Body' }            │
│    }, {});                                                      │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ↓ calls method
┌─────────────────────────────────────────────────────────────────┐
│ 2. PAGE OBJECT: hole.page.js                                    │
│    async executeHoleCommand(infoObject, outputResponse) {       │
│      await this.holeTypeDropdown.click();                       │
│      const option = this.page.getByRole('option', {...});       │
│      await option.click();                                      │
│      ...                                                        │
│    }                                                            │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ↓ uses getter
┌─────────────────────────────────────────────────────────────────┐
│ 3. PAGE OBJECT GETTER: hole.page.js                             │
│    get holeTypeDropdown() {                                     │
│      return this.page.locator(HOLE_LOCATORS.holeTypeDropdown);  │
│    }                                                            │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ↓ retrieves selector
┌─────────────────────────────────────────────────────────────────┐
│ 4. LOCATORS FILE: hole.locators.js                              │
│    HOLE_LOCATORS = {                                            │
│      holeTypeDropdown: '//span[contains(text(),"Type")]//...'   │
│    }                                                            │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ↓ passes to Playwright
┌─────────────────────────────────────────────────────────────────┐
│ 5. PLAYWRIGHT                                                   │
│    page.locator('//span[contains(text(),"Type")]//...')         │
│      .click()                                                   │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ↓ interacts with
┌─────────────────────────────────────────────────────────────────┐
│ 6. BROWSER                                                      │
│    Finds element matching selector                              │
│    Performs click action                                        │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📊 POM Layer Responsibilities

| Layer | Responsibility | What It Contains |
|-------|----------------|------------------|
| **Test** | Test logic only | test.step(), method calls, test data |
| **Page Object** | Business logic | Methods, getters, workflows |
| **Locators** | Element selectors | CSS, XPath selectors |
| **Base Page** | Common utilities | Shared functionality |
| **Browser** | Actual interaction | Clicks, fills, assertions |

---

## 🎤 Interview Answer (60-Second Script)

**Interviewer:** *"How is POM implemented in your framework?"*

**Your Answer:**

> "Our framework implements POM with **three-layer separation**: test logic, page objects, and locators.
> 
> Let me trace a real example - **Test 3D035012** for creating a hole:
> 
> **Layer 1 - Test File** (`3D035012.spec.js`):
> - Contains ONLY test logic - no locators, no Playwright actions
> - Calls page object methods: `holePage.executeHoleCommand({...})`
> - Test reads like plain English
> 
> **Layer 2 - Page Object** (`hole.page.js`):
> - Extends `BasePage` to get `this.page`
> - Contains methods like `executeHoleCommand()`, `selectHoleType()`, `setHoleParameters()`
> - Uses locators from `HOLE_LOCATORS` object
> - Defines getters: `get holeTypeDropdown() { return this.page.locator(HOLE_LOCATORS.holeTypeDropdown); }`
> - Encapsulates business logic (HOW to create a hole)
> 
> **Layer 3 - Locators File** (`hole.locators.js`):
> - Single source of truth for ALL hole-related selectors
> - Contains 50+ selectors like `holeButton`, `holeTypeDropdown`, `holeDiameter_Simple`
> - Wrapped with `guardLocators()` which throws errors on typos
> - If UI changes, we update ONE file, not 50 tests
> 
> **Benefits:**
> 1. **Reusability** - `executeHoleCommand()` used by 20+ tests
> 2. **Maintainability** - UI change? Update one locator
> 3. **Readability** - Tests are self-documenting
> 4. **Safety** - Locator guard catches typos at runtime
> 
> We have 70+ page objects in `3DAuthor/`, 85+ locator files, and all extend `BasePage` for common functionality."

---

## ✅ Key Files Summary

| File Type | Path | Purpose | Example |
|-----------|------|---------|---------|
| **Test** | `tests/**/*.spec.js` | Test logic only | `3D035012.spec.js` |
| **Page Object** | `page-objects/**/*.page.js` | Actions & methods | `hole.page.js` |
| **Locators** | `page-objects/locators/*.locators.js` | Selectors | `hole.locators.js` |
| **Base Page** | `page-objects/base/BasePage.js` | Common functionality | `BasePage.js` |
| **Index** | `page-objects/index.js` | Central exports | Exports all POs |

---

## 🔥 Practice Questions

### Q1: What are the three layers of POM in our framework?
**Answer:**
1. **Test Layer** - Test logic in `.spec.js` files
2. **Page Object Layer** - Methods and getters in `.page.js` files
3. **Locator Layer** - Selectors in `.locators.js` files

---

### Q2: Why do we separate locators into separate files?
**Answer:**
1. **Single source of truth** - One locator per element
2. **Easy maintenance** - UI change? Update one file
3. **Reusability** - Multiple page objects can share common locators
4. **Safety** - `guardLocators()` catches typos
5. **Clear organization** - 85+ locator files, easy to find

---

### Q3: What is the purpose of `BasePage` class?
**Answer:**
- **Provides `this.page`** to all page objects through inheritance
- **Common utilities** available to all POs (waitForNetworkIdle, etc.)
- **Consistency** - all POs follow same pattern
- **Single place** to add framework-wide functionality

---

### Q4: Show me the flow when a test calls a page object method

```
Test: await holePage.executeHoleCommand({...})
  ↓
Page Object: async executeHoleCommand(info, output) {
  await this.holeTypeDropdown.click();  // ← getter call
}
  ↓
Getter: get holeTypeDropdown() {
  return this.page.locator(HOLE_LOCATORS.holeTypeDropdown);
}
  ↓
Locators: HOLE_LOCATORS = {
  holeTypeDropdown: '//span[contains(text(),"Type")]//...'
}
  ↓
Playwright: page.locator('//span...').click()
  ↓
Browser: Clicks the element
```

---

### Q7: What is the (infoObject, outputResponse) pattern?
**Answer:**
- **Standard method signature** for page object methods
- `infoObject` - input parameters (configuration object)
- `outputResponse` - passthrough object for chaining/debugging
- **Consistent interface** across all page objects

Example:
```javascript
async executeHoleCommand(infoObject, outputResponse) {
  const { holeType, holePosition, parametersAndValues } = infoObject;
  // ... implementation
  return outputResponse;
}

// Usage:
await holePage.executeHoleCommand({
  holeType: 'Simple',
  holePosition: ['coord1'],
}, {});
```

---

### Q8: How does our POM differ from basic POM?
**Answer:**

| Aspect | Basic POM | Our Framework POM |
|--------|-----------|-------------------|
| **Locators** | In page object | Separate `.locators.js` files |
| **Getters** | Direct properties | Getter functions with lazy evaluation |
| **Base class** | Optional | All extend `BasePage` |
| **Method pattern** | Varies | Standard `(infoObject, outputResponse)` |

---

---

### Q10: How do we handle dynamic locators?

**Answer:**
Dynamic locators are **functions** in the locator file:

```javascript
// In hole.locators.js:
HOLE_LOCATORS = {
  // Static locator
  holeButton: '[button-id="Command_Hole"]',
  
  // Dynamic locator (function)
  threadSizeOptions: (size) => `//div[@role='option']//div[text()='${size}']`,
};

// In hole.page.js:
threadSizeOptions(size) { 
  return this.page.locator(HOLE_LOCATORS.threadSizeOptions(size)); 
}

// Usage:
await this.threadSizeOptions('M8').click();
```

---

## 💡 Key Takeaways

1. ✅ **Three-layer separation**: Tests → Page Objects → Locators
2. ✅ **Tests contain ZERO locators** - only method calls
3. ✅ **Page objects contain methods** - business logic
4. ✅ **Locators in separate files** - single source of truth
5. ✅ **All POs extend BasePage** - consistent structure
6. ✅ **guardLocators() for safety** - catches typos
7. ✅ **Getters for locators** - lazy evaluation, fresh locators
8. ✅ **Standard method pattern** - (infoObject, outputResponse)
9. ✅ **70+ page objects, 85+ locator files** - extensive coverage
10. ✅ **Easy maintenance** - UI change? Update one locator file

---

## 📌 Common Interview Follow-ups

**Q:** "What happens if we need to change a UI selector?"

**A:** "We update the selector in the locator file (e.g., `hole.locators.js`). Because all page objects and tests use that centralized locator, the change propagates automatically. Zero test changes needed."

---

**Q:** "How do you handle multiple elements with the same selector?"

**A:** "We use Playwright's `.first()`, `.last()`, `.nth(index)`, or add more specific selectors. In our framework, we document why `.first()` is needed with a comment."

```javascript
get holeTypeDropdown() { 
  // Using .first() because dialog may have multiple dropdowns
  return this.page.locator(HOLE_LOCATORS.holeTypeDropdown).first(); 
}
```

---

**Q:** "Can you show me a complete method in a page object?"

**A:** *(Reference the `executeHoleCommand()` method above)*

---

# 3. Custom Fixture Framework

The project uses:

```
Custom base-test fixtures
```

Fixtures are one of the important Playwright features.

They allow dependency injection.

Instead of creating objects manually:

```typescript
const loginPage = new LoginPage(page);
```

Framework automatically provides page objects.

---

## Example Without Fixture

```typescript
test("Login", async({page})=>{

const loginPage = new LoginPage(page);

await loginPage.login();

});
```

---

## Example With Fixture

```typescript
test("Login", async({loginPage})=>{

await loginPage.login();

});
```

---

## Fixture Flow

```
Test Case

    |
    ↓

Custom Fixture

    |
    ↓

Create Page Objects

    |
    ↓

Inject Objects into Test
```

Advantages:

- Less duplicate code
- Cleaner tests
- Better scalability
- Central object management

---

# 4. Reporting Framework: Allure

The project uses:

```
allure-playwright
```

for test reporting.

---

## Reporting Flow

```
Test Execution

       ↓

Playwright

       ↓

Allure Adapter

       ↓

Allure HTML Report
```

---

## Allure Report Provides

- Test execution status
- Passed/failed tests
- Error details
- Screenshots
- Attachments
- Execution steps
- Test history

---

# 5. Custom Playwright Wrapper

The project uses:

```
run-playwright.js
```

as a custom execution wrapper.

Normal Playwright execution:

```
npx playwright test
```

Company execution:

```
run-playwright.js

        |

        ↓

npx playwright test
```

---

## Purpose of Custom Wrapper

The wrapper adds company-specific functionality.

Features:

- Multi-environment execution
- User pool management
- AWS region switching
- Custom reporting enhancements

---

# 6. Multi Environment Support

The framework supports multiple environments:

```
dev
qa
preprod
prod
```

---

## Example

Instead of changing code:

```
Application URL
Database
Credentials
Configuration
```

The framework loads environment-specific values.

Example:

```
ENV=qa
```

Loads:

```
qa configuration
```

---

## Benefits

- Same test code for multiple environments
- Easy deployment testing
- Less configuration changes

---

# 7. User Pool Management

The framework manages multiple test users.

Example:

```
users.json

{
 "admin":
 {
    "username":"admin_user"
 },

 "tester":
 {
    "username":"tester_user"
 }
}
```

---
# User pool and CI - short notes

- The full-suite pipeline has **17 parallel jobs**, with **one Playwright worker per job**.
- Each worker can be assigned multiple spec folders, which it runs **sequentially**. Different jobs run in parallel.
- On the first pool-backed login in a folder, the worker allocates a user. Subsequent specs in that folder normally reuse the user and authentication.
- When moving to another folder, the worker normally allocates a new user and releases the previous one. It doesn't keep one user for the entire job.
- Typically, around **17 users** are allocated when all jobs are active. Briefly more can be allocated during folder changes.
- The repo lists **55 standard** and **9 Canary** members; actual live availability depends on the pool service.

---

---
Benefits:

- Avoid hardcoded users
- Supports parallel execution
- Easy user rotation
- Better test isolation

---

# 8. AWS Region Switching

The framework supports AWS region-based execution.

Example:

```
Regions:

US

EU

APAC
```

The framework handles:

```
Region

   ↓

Environment

   ↓

Configuration

   ↓

Test Execution
```

---

Benefits:

- Validate application in multiple regions
- Reduce manual configuration
- Support global deployments

---

# 9. Final Framework Classification

The company framework can be classified as:

```
================================================

        Hybrid Playwright Framework

================================================


Core Framework:

    Playwright Test Runner


Design Pattern:

    Page Object Model (POM)


Architecture:

    Custom Fixtures
    Page Object Injection


Reporting:

    Allure Reporting


Execution:

    Custom Playwright Wrapper


Configuration:

    Multi Environment Support


Additional Features:

    User Pool Management
    AWS Region Switching


================================================
```

---

# 10. Interview Answer

## Question:
"What Playwright framework have you worked on?"

## Answer:

I have worked on a **Hybrid Playwright Automation Framework** built using the Playwright Test Runner.

The framework follows the **Page Object Model architecture** with custom fixtures for dependency injection and page object management.

It uses **Allure reporting** for execution reports and supports multiple environments like dev, QA, pre-production, and production.

The framework also includes a custom execution wrapper for handling environment configuration, user pool management, AWS region switching, and customized reporting.

---

# Framework Learning Mapping

To understand this framework completely, learn in this order:

```
Playwright Core
        |
        ↓
Page Object Model
        |
        ↓
Custom Fixtures
        |
        ↓
Test Data Management
        |
        ↓
Configuration Management
        |
        ↓
Reporting (Allure)
        |
        ↓
API Integration
        |
        ↓
CI/CD Pipeline
        |
        ↓
Complete Hybrid Framework
```
