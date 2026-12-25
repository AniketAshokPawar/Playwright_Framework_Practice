# Fixtures in Playwright Framework

## What are Fixtures?

Fixtures are a mechanism in Playwright that helps to create and manage reusable objects/resources before running tests.

In a framework, fixtures are mainly used to:

- Create Page Objects automatically
- Avoid creating objects manually in every test
- Provide reusable objects directly to test cases
- In-built Playwright fixtures e.g. - Browser, context, Page, BaseUrl, Viewport, headless etc.
---

# Why do we need Custom Fixtures?

Before using fixtures, we manually created Page Object instances inside every test.

Example:

```ts
test("Login", async({page})=>{

    const loginPage = new LoginPage(page);

    const studentRegistrationPage = 
        new StudentRegistrationPage(page);

    await loginPage.login(
        "admin",
        "admin123"
    );

});
```

Problems:

- Same object creation code repeats in every test.
- Tests become longer.
- Maintenance becomes difficult when the framework grows.

---

# Solution: Custom Fixtures

With custom fixtures, Playwright creates Page Objects automatically.

After using fixtures:

```ts
test("Login", async({
    page,
    loginPage,
    studentRegistrationPage
})=>{

    await loginPage.login(
        "admin",
        "admin123"
    );

});
```

No need to write:

```ts
new LoginPage(page)
```

or

```ts
new StudentRegistrationPage(page)
```

because fixtures handle object creation.

---

# Fixture Flow

```
Test File

     |
     |
     ↓

Custom Fixture

     |
     |
     ↓

Create Page Object

     |
     |
     ↓

Page Class

     |
     |
     ↓

BasePage

     |
     |
     ↓

Playwright Actions
```

---

# Folder Structure

```
Playwright Practice

├── pages
│   ├── BasePage.ts
│   ├── LoginPage.ts
│   └── StudentRegistrationPage.ts
│
├── fixtures
│   └── test-fixtures.ts
│
└── tests
    └── POM_tests
        └── test_with_POM.spec.ts
```

---

# Creating Custom Fixture File

File:

```
fixtures/test-fixtures.ts
```

Code:

```ts
import {test as base} from '@playwright/test';
import {LoginPage} from '../pages/LoginPage';
import {StudentRegistrationPage} from '../pages/StudentRegistrationPage';


type MyFixtures = {

    loginPage: LoginPage;

    studentRegistrationPage: StudentRegistrationPage;

};


export const test = base.extend<MyFixtures>({

    loginPage: async ({page}, use)=>{

        const loginPage = new LoginPage(page);

        await use(loginPage);

    },


    studentRegistrationPage: async ({page}, use)=>{

        const studentRegistrationPage =
            new StudentRegistrationPage(page);

        await use(studentRegistrationPage);

    }

});
```

---

# Understanding Fixture Code

## Import Playwright Test

```ts
import {test as base} from '@playwright/test';
```

We rename Playwright's default test as `base`.

Reason:

We will extend the existing Playwright test and add our own fixtures.

---

# Fixture Type Definition

```ts
type MyFixtures = {

    loginPage: LoginPage;

    studentRegistrationPage: StudentRegistrationPage;

};
```

This tells TypeScript:

"We are creating two custom fixtures."

Fixtures:

```
loginPage
studentRegistrationPage
```

Their types are:

```
LoginPage object
StudentRegistrationPage object
```

---

# Extending Playwright Test

```ts
export const test = base.extend<MyFixtures>({
```

Meaning:

Create a new custom test by extending Playwright's existing test.

Now our test supports:

```ts
loginPage
```

and

```ts
studentRegistrationPage
```

---

# Creating LoginPage Fixture

```ts
loginPage: async ({page}, use)=>{

    const loginPage = new LoginPage(page);

    await use(loginPage);

}
```

Flow:

```
Playwright creates page

        ↓

new LoginPage(page)

        ↓

use(loginPage)

        ↓

Test receives loginPage
```

---

# Creating StudentRegistrationPage Fixture

```ts
studentRegistrationPage: async ({page}, use)=>{

    const studentRegistrationPage =
        new StudentRegistrationPage(page);

    await use(studentRegistrationPage);

}
```

Flow:

```
Playwright creates page

        ↓

new StudentRegistrationPage(page)

        ↓

use(studentRegistrationPage)

        ↓

Test receives studentRegistrationPage
```

---

# Understanding use()

`use()` passes the created object to the test.

Example:

Fixture:

```ts
await use(loginPage);
```

Test receives:

```ts
async({loginPage})=>{

}
```

Flow:

```
Object Created

      ↓

use(object)

      ↓

Injected into test

      ↓

Test uses object
```

---

# Using Fixtures in Test

Before Fixtures:

```ts
import {test,expect} from '@playwright/test';
import {LoginPage} from '../../pages/LoginPage';


test("Login", async({page})=>{

    const loginPage = new LoginPage(page);

});
```

---

After Fixtures:

```ts
import {expect} from '@playwright/test';
import {test} from '../../fixtures/test-fixtures';


test("Login", async({
    page,
    loginPage,
    studentRegistrationPage
})=>{

});
```

---

# Complete Test Example

```ts
import {expect} from '@playwright/test';
import {test} from '../../fixtures/test-fixtures';


const loginPageUrl =
'file:///C:/Users/z00575dy/OneDrive - Siemens AG/Desktop/PlayWright Practice/POM_Webpages/login.html';


test("Login", async({
    page,
    loginPage,
    studentRegistrationPage
})=>{


    await page.goto(loginPageUrl);


    await loginPage.login(
        "admin",
        "admin123"
    );


    await expect(page.locator("#welcomeMsg"))
        .toContainText("Welcome Admin");


    await studentRegistrationPage.register(
        "Aniket",
        "aniket.pawar@gmail.com",
        "1234567890",
        "male",
        "Playwright",
        "India",
        true
    );


    await expect(page.locator("#successMsg"))
        .toContainText(
            "Student Registered Successfully"
        );

});
```

---

# BasePage vs Fixtures

## BasePage

Purpose:

Reuse common actions.

Examples:

```ts
click()

fill()

check()

selectOption()
```

Flow:

```
Page Class
     |
     ↓
BasePage
     |
     ↓
Playwright
```

---

## Fixtures

Purpose:

Reuse object creation.

Examples:

```ts
loginPage

studentRegistrationPage
```

Flow:

```
Test

 ↓

Fixture

 ↓

Page Object
```

---

# Advantages of Fixtures

## 1. Removes Object Creation Code

Without fixtures:

```ts
const loginPage =
new LoginPage(page);
```

With fixtures:

```ts
async({loginPage})
```

---

## 2. Cleaner Tests

Tests focus only on business actions.

Example:

```ts
await loginPage.login();
```

instead of:

```ts
const loginPage = new LoginPage(page);
await loginPage.login();
```

---

## 3. Better Maintainability

If Page Object creation changes:

Before:

Need to update many test files.

After:

Update only:

```
fixtures/test-fixtures.ts
```

---

## 4. Scalable Framework

For large projects:

```
100+ tests

        ↓

same fixtures

        ↓

same Page Objects
```

---

# Interview Questions

## Q1. Why do we use fixtures in Playwright?

Answer:

Fixtures are used to create and manage reusable objects automatically and provide them to tests. They reduce duplicate code and improve framework maintainability.

---

## Q2. Difference between BasePage and Fixtures?

Answer:

BasePage contains reusable Playwright actions like click, fill, and check.

Fixtures create and provide reusable objects like Page Objects to tests.

---

## Q3. What is use() in Playwright fixtures?

Answer:

`use()` passes the created fixture object to the test so that the test can access and use it.

---

## Q4. Why use base.extend()?

Answer:

`base.extend()` is used to create custom fixtures by extending Playwright's built-in test functionality.

---

# Final Framework Structure

```
Test

 |
 ↓

Custom Fixture

 |
 ↓

Page Object Class

 |
 ↓

BasePage

 |
 ↓

Playwright API
```

Fixtures + POM + BasePage together create a scalable Playwright automation framework.


# Playwright Fixtures Guide

## Top 5-6 Most Used Fixtures in company repo

---

## **1. `page`**

**Type**: Playwright `Page` instance  
**Usage**: Pass to feature-specific page objects, direct Playwright operations

```javascript
test('my test', async ({ page }) => {
  // Instantiate feature-specific page objects
  const holePage = new HolePage(page, threeDAuthor);
  const sketchPage = new SketchPage(page, threeDAuthor);
  
  // Direct page operations (when needed)
  await page.waitForLoadState('networkidle');
});
```

---

## **2. `loginPage`**

**Type**: `LoginPage` instance  
**Usage**: Handle authentication (used in almost every test)

```javascript
test('my test', async ({ loginPage }) => {
  // Standard login flow
  await loginPage.performLogin();
  
  // Custom navigation
  await loginPage.navigate('/custom-path');
  
  // Login with specific user type
  await loginPage.performLogin({ userType: 'admin' });
});
```

**Common Methods**:
- `performLogin()` - Full login flow
- `navigate(path)` - Navigate to specific URL

---

## **3. `threeDAuthor`**

**Type**: `ThreeDAuthorPage` instance  
**Usage**: Core 3D Author operations (most important fixture)

```javascript
test('my test', async ({ threeDAuthor }) => {
  // Open file in 3D Author
  await threeDAuthor.openFileIn3DAuthor({
    projectName: '3D008_HoleCommand',
    fileName: 'CreateHoleTestFile.prt',
    replace: false,
    source: 'file',
    uploadtoHomeFolder: false,
    newProjectFlag: false,
  });
  
  // Execute commands
  await threeDAuthor.clickHoleCommand({}, {});
  await threeDAuthor.clickSketchCommand({}, {});
  await threeDAuthor.clickExtrudeCommand({}, {});
  
  // Undo/Redo operations
  await threeDAuthor.clickUndo({});
  await threeDAuthor.clickRedo({});
  
  // Model assertions
  await threeDAuthor.assertModel({
    assertArray: MODEL_COORDINATES.ExpectedState,
  }, {});
});
```

**Common Methods**:
- `openFileIn3DAuthor()` - Open files in 3D Author
- `clickHoleCommand()`, `clickSketchCommand()`, `clickExtrudeCommand()` - Command clicks
- `clickUndo()`, `clickRedo()` - Undo/redo operations
- `assertModel()` - Model state validation
- `close3DAuthor()` - Close 3D Author (with save prompts)
- `Save_SaveAsFile()` - Save operations

---

## **4. `projectsPage`**

**Type**: `ProjectsPage` instance  
**Usage**: Project selection and management

```javascript
test('my test', async ({ projectsPage }) => {
  // Select existing project
  await projectsPage.selectProject('ProjectName');
  
  // Open project
  await projectsPage.openProject({ 
    projectName: 'MyProject' 
  });
  
  // Create new project
  await projectsPage.createProject({ 
    name: 'NewProject',
    description: 'Test project' 
  });
});
```

**Common Methods**:
- `selectProject(name)` - Select project by name
- `openProject()` - Open project
- `createProject()` - Create new project

---

## **5. `testConstantInitializer`** ⚡ (Auto)

**Type**: Auto fixture (runs automatically)  
**Usage**: Extracts test metadata from title, no declaration needed

```javascript
// Title format: "testId - testName"
test('3D035012 - Validate Simple hole Creation', async ({ }) => {
  // Automatically sets (no code needed):
  // testConstant.jsonId = '3D035012'
  // testConstant.testName = 'Validate Simple hole Creation'
  // testConstant.triggeredBy = 'user@email.com' (from CI/CD)
  // testConstant.pipelineId = '12345' (from GitLab CI)
  
  // Access in page objects:
  console.log(testConstant.jsonId); // '3D035012'
});
```

**What it does**:
- Parses test title into `testId` and `testName`
- Detects CI/CD pipeline information
- Sets values in `testConstant` for use in page objects
- **MUST run first** - declared first in base-test.js

**Environment Variables Used**:
- `TEST_TRIGGERED_BY` - Manual trigger source
- `GITLAB_USER_LOGIN` - GitLab user
- `CI_PIPELINE_ID` - GitLab pipeline ID

---

## **6. `failureScreenshot`** ⚡ (Auto)

**Type**: Auto fixture (captures on failure)  
**Usage**: Automatically captures full-page screenshot on test failure

```javascript
test('my test', async ({ page }) => {
  // If test fails, screenshot is automatically captured
  // and attached to Allure/HTML report
  // No explicit code needed
  
  await page.click('.some-button'); // If this fails...
  // Screenshot is captured automatically
});
```

**Behavior**:
- Captures full-page screenshot on test failure
- Also captures when `captureAllArtifacts` is enabled
- Stored in `testInfo.failureScreenshot`
- Automatically attached to test reports by `artifactCollector`

**Configuration**:
```javascript
// In playwright.config.js
captureAllArtifacts: process.env.CAPTURE_ALL_ARTIFACTS === 'true'
```

---

## **Typical Test Signature**

Most tests use this combination of fixtures:

```javascript
const { test, expect } = require('../../../base-test');
const { HolePage } = require('../../../../page-objects/3DAuthor');

test(`${testId} - ${testName}`, 
  { tag: ['@basic', '@ext-basic'] }, 
  async ({ page, loginPage, projectsPage, threeDAuthor }) => {
    // 👆 These 4 are the most common combination
    
    // Instantiate feature-specific page objects
    const holePage = new HolePage(page, threeDAuthor);
    
    await test.step('Step 1: Login', async () => {
      await loginPage.performLogin();
    });
    
    await test.step('Step 2: Open file', async () => {
      await threeDAuthor.openFileIn3DAuthor({
        projectName: 'MyProject',
        fileName: 'file.prt',
        replace: false,
        source: 'file',
      });
    });
    
    // Continue with test steps...
  }
);
```

---

## **Other Available Fixtures**

### **`baseURL`** (Configuration)
- **Type**: `string`
- **Usage**: Resolves environment URL from `TEST_ENVIRONMENT`
```javascript
test('my test', async ({ baseURL }) => {
  console.log(`Testing against: ${baseURL}`);
});
```

### **`context`** (Override)
- **Type**: `BrowserContext`
- **Usage**: Pre-configured browser context with:
  - Viewport: 1920x1080
  - HTTPS errors: ignored
  - Video recording: enabled
  - Folder-based authentication

### **`artifactCollector`** ⚡ (Auto)
- **Type**: Auto fixture
- **Usage**: Collects screenshots, videos, Atlas sessions
- Runs last (teardown in reverse order)

### **`atlasSessionContext`** ⚡ (Auto)
- **Type**: Auto fixture
- **Usage**: Manages Atlas session tracking

### **`autoUserPoolCleanup`** ⚡ (Auto)
- **Type**: Auto fixture
- **Usage**: User pool management when `USE_USER_POOL=true`

### **`customCursorSetup`** ⚡ (Auto)
- **Type**: Auto fixture
- **Usage**: Injects custom cursor overlay for videos

---

## **Fixture Execution Order**

```
1. testConstantInitializer (setup)    ⚡ Auto
2. autoUserPoolCleanup (setup)        ⚡ Auto
3. atlasSessionContext (setup)        ⚡ Auto
4. customCursorSetup (setup)          ⚡ Auto
5. context (setup)
6. page (setup)
7. loginPage, projectsPage, threeDAuthor (setup)
8. baseURL (setup)
9. failureScreenshot (setup)          ⚡ Auto
   
   --- TEST EXECUTION ---
   
10. failureScreenshot (teardown)      ⚡ Auto
11. baseURL (teardown)
12. loginPage, projectsPage, threeDAuthor (teardown)
13. page (teardown)
14. context (teardown)
15. customCursorSetup (teardown)      ⚡ Auto
16. atlasSessionContext (teardown)    ⚡ Auto
17. autoUserPoolCleanup (teardown)    ⚡ Auto
18. testConstantInitializer (teardown) ⚡ Auto
19. artifactCollector (teardown)       ⚡ Auto - LAST
```

---

## **Best Practices**

1. **Always declare fixtures you use** in test signature:
   ```javascript
   async ({ page, loginPage, threeDAuthor }) => { }
   ```

2. **Use `page` for feature-specific POs**:
   ```javascript
   const holePage = new HolePage(page, threeDAuthor);
   ```

3. **Follow title format** for `testConstantInitializer`:
   ```javascript
   test('3D035012 - Validate Simple hole Creation', ...)
   ```

4. **Auto fixtures run without declaration** - no need to add them to signature

5. **Wrap all actions in `test.step()`**:
   ```javascript
   await test.step('Step 1: Description', async () => {
     await loginPage.performLogin();
   });
   ```

---

## **Quick Reference**

| Fixture | Type | Auto? | Most Common Use |
|---------|------|-------|-----------------|
| `page` | Page | No | Feature-specific page objects |
| `loginPage` | LoginPage | No | Authentication |
| `threeDAuthor` | ThreeDAuthorPage | No | 3D Author operations |
| `projectsPage` | ProjectsPage | No | Project management |
| `testConstantInitializer` | Void | ✅ Yes | Test metadata extraction |
| `failureScreenshot` | Void | ✅ Yes | Failure screenshots |
| `artifactCollector` | Void | ✅ Yes | Artifact collection |
| `baseURL` | String | No | Environment URL |
| `context` | BrowserContext | No | Pre-configured context |

---
# When to Make a Page Object a Fixture

Create a fixture when the page object is used by many tests and has common setup or dependencies you want to manage in one place.

Create it directly in a test when it is only needed by a few feature-specific tests or its setup is unique to that test.

**Rule of thumb:** Fixtures are for reusable object setup—not for individual page-object methods.

