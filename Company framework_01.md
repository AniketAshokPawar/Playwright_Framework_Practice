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
| `timeout` | `900000` ms (15 min) | Long timeout for slow NX cloud operations |
| `fullyParallel` | `false` | Tests run one-by-one |
| `expect.timeout` | `15000` ms | Max wait time for assertions |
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
