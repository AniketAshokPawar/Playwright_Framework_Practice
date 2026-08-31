# Test Data Management in Playwright Framework

## What is Test Data Management?

Test Data Management is a practice of separating **test data** from **test logic**.

Instead of writing test data directly inside test cases, we maintain it separately and use it in our tests.

Example:

❌ Hardcoded test data:

```ts
await loginPage.login(
    "admin",
    "admin123"
);
```

✅ Using test data:

```ts
await loginPage.login(
    loginData.username,
    loginData.password
);
```

---

# Why do we need Test Data Management?

## 1. Reusability

The same test data can be used in multiple test cases.

Example:

```
tests/
 |
 ├── login.spec.ts
 ├── dashboard.spec.ts
 └── profile.spec.ts
```

All tests can use:

```
test-data/loginData.json
```

---

## 2. Easy Maintenance

Without test data management:

```ts
login("admin","admin123")
```

If username changes, we need to update multiple test files.

With separate test data:

```json
{
 "username":"admin01",
 "password":"admin123"
}
```

Change once and all tests use the updated value.

---

## 3. Separation of Concerns

Test file should contain only:

- Test flow
- Validation
- Business logic

Test data should contain:

- Usernames
- Passwords
- Input values
- Expected values

---

# Test Data Management Approaches

## 1. Hardcoded Data (Not Recommended)

Example:

```ts
await loginPage.login(
    "admin",
    "admin123"
);
```

Problems:

- Difficult maintenance
- Duplicate data
- Not reusable

---

# 2. Data Object Inside Test File

Example:

```ts
const loginData = {

    username: "admin",
    password: "admin123"

};
```

Usage:

```ts
await loginPage.login(
    loginData.username,
    loginData.password
);
```

Problem:

- Data is still inside the test file.
- Cannot easily share between tests.

---

# 3. Separate TypeScript Data File

Folder structure:

```
test-data/

    loginData.ts

    studentData.ts
```

---

## loginData.ts

```ts
export const loginData = {

    username: "admin",
    password: "admin123"

};
```

---

## Import in Test

```ts
import {loginData} from "../../test-data/loginData";
```

Usage:

```ts
await loginPage.login(
    loginData.username,
    loginData.password
);
```

Advantages:

- Reusable
- Easy maintenance
- Better framework structure

---

# 4. JSON Test Data (Most Common)

In many Playwright frameworks, JSON files are used to store test data.

Folder structure:

```
test-data/

    loginData.json

    studentData.json
```

---

# loginData.json

```json
{
    "username": "admin",
    "password": "admin123"
}
```

---

# studentData.json

```json
{
    "studentName": "Aniket",
    "email": "aniket.pawar@gmail.com",
    "mobile": "1234567890",
    "gender": "male",
    "course": "Playwright",
    "country": "India",
    "terms": true
}
```

---

# Import JSON Data in Test

```ts
import loginData from "../../test-data/loginData.json";

import studentData from "../../test-data/studentData.json";
```

Important:

The import variable name is decided by us.

Example:

```ts
import data from "../../test-data/loginData.json";
```

also works.

Here:

```ts
loginData
```

is only a variable name.

It does not come from JSON.

---

# Using JSON Data

Example:

```ts
await loginPage.login(
    loginData.username,
    loginData.password
);
```

Student registration:

```ts
await studentRegistrationPage.register(

    studentData.studentName,

    studentData.email,

    studentData.mobile,

    studentData.gender,

    studentData.course,

    studentData.country,

    studentData.terms

);
```

---

# Single User vs Multiple Users

## Single User JSON

Structure:

```json
{
    "username":"admin",
    "password":"admin123"
}
```

This is an object.

Access:

```ts
loginData.username
```

---

## Multiple Users JSON

Structure:

```json
[
    {
        "username":"admin",
        "password":"admin123"
    },

    {
        "username":"user1",
        "password":"user123"
    },

    {
        "username":"guest",
        "password":"guest123"
    }
]
```

This is an array of objects.

---

## Import remains same

```ts
import loginData from "../../test-data/loginData.json";
```

Only the data structure changes.

---

# Accessing Multiple Users

## Not Recommended in Framework

```ts
loginData[0].username

loginData[1].username
```

This is mainly for understanding arrays.

---

## Recommended Industry Approach

Use loops:

```ts
for(const user of loginData){

    await loginPage.login(
        user.username,
        user.password
    );

}
```

Here every iteration gets one user object.

---

# Data Flow in Framework

```
JSON File

    |
    ↓

Import Data

    |
    ↓

Test File

    |
    ↓

Page Object Method

    |
    ↓

Playwright Action
```

Example:

```
loginData.json

      ↓

loginData.username

      ↓

loginPage.login()

      ↓

username textbox fill
```

---

# Test Data Management with Framework Components

Current framework:

```
Test

 |

Fixture

 |

Page Object

 |

BasePage

 |

Playwright
```

With Test Data:

```
Test Data JSON

 |

Test

 |

Fixture

 |

Page Object

 |

BasePage

 |

Playwright
```

---

# Advantages of JSON Test Data

- Easy to read
- Easy to update
- Separates data and code
- Reusable across tests
- Supports Data Driven Testing
- Language independent

---

# Interview Questions

## Q1. Why do we separate test data from test scripts?

Answer:

To improve maintainability, reusability, and readability by keeping test logic separate from input data.

---

## Q2. Where do you maintain test data in Playwright framework?

Answer:

Usually in a separate `test-data` folder using JSON files, TypeScript files, environment files, or external sources.

---

## Q3. Difference between TypeScript data file and JSON data file?

TypeScript file:

- Can contain logic
- Can contain variables/functions
- Uses export/import

JSON file:

- Contains only data
- No logic
- Used mainly for test data management

---

## Q4. Does import name come from JSON file?

No.

Example:

```ts
import loginData from "./loginData.json";
```

`loginData` is a variable name created by the developer.

---

# Current Framework Structure After Test Data Management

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
├── test-data
│   ├── loginData.json
│   └── studentData.json
│
├── tests
│   └── test_with_POM.spec.ts
│
└── playwright.config.ts
```

---

# Summary

Test Data Management helps us:

- Keep test data separate from test logic
- Avoid hardcoded values
- Reuse data across tests
- Maintain large automation frameworks easily

Common industry approach:

```
JSON Test Data
        +
POM
        +
Fixtures
        +
BasePage
        =
Scalable Playwright Framework
```
# Test Data Management & Data-Driven Testing (DDT)

## Overview

Test data is centralized in `testData/` folder with coordinate-driven testing as the primary DDT pattern.

---

## **1. Coordinate Data Files** (Primary DDT Pattern)

📁 **Location**: `testData/coordinates/`

### Main Coordinate Files

| File | Used In | Purpose |
|------|---------|---------|
| **`model-coordinates.js`** | 150+ test files | 3D world coordinates for model features |
| **`sketch-coordinates.js`** | Sketch tests | Sketch operation coordinates |
| **`expected-model-states.js`** | Model validation | Expected model properties after operations |
| **`drawingCommands_Coordinates.js`** | 2D Author tests | 2D drawing coordinates |
| **`draftModelCoordinates.js`** | Draft commands | Draft-specific coordinates |

### Feature-Specific Files

```
extrudeModelCoordinates.js       → 3D Extrude operations
blendModelCoordinates.js         → Blend operations
chamferModelCoordinates.js       → Chamfer operations
mirrorModelCoordinates.js        → Mirror operations
patternModelCoordinates.js       → Pattern operations
revolveModelCoordinates.js       → Revolve operations
sweepModelCoordinates.js         → Sweep operations
sheetMetalCoordinates.js         → Sheet metal operations
assemblyConstraintCoordinates.js → Assembly constraints
```

### Usage Example

```javascript
// Import coordinates
const { MODEL_COORDINATES } = require('../../../../testData/coordinates/model-coordinates');

// Use coordinate key in test
const holePosition = ['CreateHoleTest_VerticalPlanarFace'];

await test.step('Step 4: Execute Hole Command', async () => {
  await holePage.executeHoleCommand({
    holePosition,  // References MODEL_COORDINATES internally
    holeType: 'Simple',
    parametersAndValues: { Extent: 'Through Body' },
  }, {});
});

// Validate model state
const expectedModelState = MODEL_COORDINATES.CreateHoleTest_SimpleHoleWithThroughBody;

await test.step('Step 5: Assert model state', async () => {
  await threeDAuthor.assertModel({
    assertArray: expectedModelState,
  }, {});
});
```

### Coordinate Data Format

```javascript
// model-coordinates.js
const MODEL_COORDINATES = {
  // Format: [x, y, z] - World coordinates
  CreateHoleTest_VerticalPlanarFace: [
    307.5127258300781, 
    1115.0184688898626, 
    -208.46126578946405
  ],
  
  // Body ID reference
  CreateHoleTest_VerticalPlanarFace_BodyId: "1:CreateHoleTestFile.prt|JRkm",
  
  // Expected model state after operation
  CreateHoleTest_SimpleHoleWithThroughBody: [
    {
      faces: 7,
      edges: 5,
      minRadiusCurvature: 6.736292171330276e-14,
      surfaceArea: 730733.4317833928,
      color: 129,
    },
    {
      faces: 16,
      edges: 41,
      minRadiusCurvature: 5,
      surfaceArea: 525247.3415581036,
      color: 129,
    },
  ],
};
```

---

## **2. User Pool Data** (User Iteration DDT)

📁 **Location**: `testData/test-users/`

### Files
- `test-users.js` - User credential management
- `config/users.json` - User credentials (username/password)
- `config/accounts.js` - Account mapping per environment

### Usage Example

```javascript
const { getTestUser } = require('../../testData/test-users/test-users');

// Get specific user
await loginPage.performLogin({ userType: 'member1' });

// Iterate over user pool (DDT pattern)
const allUsers1Keys = [
  ...Array.from({ length: 30 }, (_, i) => `member${i + 1}`),
  'member52', 'member53', 'member54',
];

const allUsers1 = allUsers1Keys.map((key) => ({ key, ...getTestUser(key) }));

for (const user of allUsers1) {
  test(`Test for ${user.key}`, async ({ page, loginPage }) => {
    await loginPage.performLogin({ userType: user.key });
    // Test steps...
  });
}
```

**Example File**: `tests/deleteProjectsForAllUsers/deleteProjectsForAllUsers.spec.js` (iterates 33 users)

---

## **3. Test Constants** (Configuration DDT)

📁 **Location**: `testData/test-constant.js`

### Constant Types

| Category | Examples | Usage |
|----------|----------|-------|
| **Timing** | `waitFor1Sec`, `waitFor5Sec`, `waitFor30Sec` | Standardized wait times |
| **Environment** | `environment`, `region` | Environment configuration |
| **Runtime** | `jsonId`, `testName`, `projectName` | Set by `testConstantInitializer` fixture |

### Usage Example

```javascript
const testConstant = require('../../../testData/test-constant');

// Use timing constants
await page.waitForTimeout(testConstant.waitFor5Sec);

// Access test metadata (set automatically by fixture)
console.log(testConstant.jsonId);     // '3D035012'
console.log(testConstant.testName);   // 'Validate Simple hole Creation...'
```

---

## **4. Test Messages** (Validation Data)

📁 **Location**: `testData/test-messages.js`

### Message Categories

| Category | Purpose | Example |
|----------|---------|---------|
| **Success** | Save/operation success messages | `success_save: 'File saved.'` |
| **Warning** | Dialog/prompt text | `DeleteItemDialogText: 'Are you sure...'` |
| **Error** | Error state validation | `componentPlacementError: 'Place operation failed.'` |

### Usage Example

```javascript
const testMessages = require('../../../testData/test-messages');

// Validate success message
await expect(page.locator('.toast')).toHaveText(testMessages.success_save);

// Validate warning dialog
await expect(page.locator('.dialog-text')).toContainText(testMessages.DeleteItemDialogText);
```

---

## **5. Centralized Exports** (Index Pattern)

📁 **Location**: `testData/index.js`

All test data exported from one central location:

```javascript
const { 
  MODEL_COORDINATES, 
  EXPECTED_MODEL_STATES, 
  SKETCH_COORDINATES,
  TEST_USERS,
  getTestUser,
  getCoordinates,
} = require('./testData');
```

### Import Options

```javascript
// Option 1: Direct import (more common)
const { MODEL_COORDINATES } = require('../../../../testData/coordinates/model-coordinates');

// Option 2: Via index (centralized)
const { MODEL_COORDINATES } = require('../../../../testData');
```

---

## **DDT Patterns Summary**

| Pattern | Implementation | Files | Example |
|---------|---------------|-------|---------|
| **Coordinate-Based** | Object key-value lookup | 50+ files | `MODEL_COORDINATES.CreateHoleTest_VerticalPlanarFace` |
| **Expected State** | Object with model properties | 1 main file | `EXPECTED_MODEL_STATES.CreateHoleTest_SimpleHoleWithThroughBody` |
| **User Pool** | `for...of` iteration | 1 file (33 users) | `deleteProjectsForAllUsers.spec.js` |
| **Constants** | Module exports lookup | 2 files | `testConstant.waitFor5Sec` |
| **Dynamic Lookup** | Helper functions | Via index | `getTestUser('member1')`, `getCoordinates(key)` |

---

## **Test Files Using DDT**

### 3D Author Tests (150+ files)
```
tests/3DAuthor/3D008_HoleCommand/**/*.spec.js      → MODEL_COORDINATES
tests/3DAuthor/3D009_BlendCommand/**/*.spec.js     → blendModelCoordinates
tests/3DAuthor/3D010_ChamferCommand/**/*.spec.js   → chamferModelCoordinates
tests/3DAuthor/3D011_BooleanCommands/**/*.spec.js  → MODEL_COORDINATES
tests/3DAuthor/3D012_FacesCommands/**/*.spec.js    → MODEL_COORDINATES
```

### 2D Author Tests (80+ files)
```
tests/2DAuthor/2DFT0020_CreateDrawingCommand/**/*.spec.js           → MODEL_COORDINATES
tests/2DAuthor/2DFT0021_BaseView/**/*.spec.js                       → DRAWING_COORDINATES
tests/2DAuthor/2DFT0028_InCommandDrawingViewSettings/**/*.spec.js   → drawingCommandsCoordinates
tests/2DAuthor/2DFT009_2DSectionViewCommand/**/*.spec.js            → draftModelCoordinates
```

### User Pool Tests
```
tests/deleteProjectsForAllUsers/deleteProjectsForAllUsers.spec.js   → TEST_USERS (33 users)
```

---

## **Best Practices**

### ✅ DO

1. **Use coordinate keys from existing files**:
   ```javascript
   const holePosition = ['CreateHoleTest_VerticalPlanarFace'];
   ```

2. **Import expected states for validation**:
   ```javascript
   const expectedState = MODEL_COORDINATES.CreateHoleTest_SimpleHoleWithThroughBody;
   await threeDAuthor.assertModel({ assertArray: expectedState }, {});
   ```

3. **Use test constants for timing**:
   ```javascript
   await page.waitForTimeout(testConstant.waitFor5Sec);
   ```

4. **Use test messages for text validation**:
   ```javascript
   await expect(toast).toHaveText(testMessages.success_save);
   ```

5. **Add new coordinates to appropriate files**:
   ```javascript
   // Add to model-coordinates.js when creating new test
   NewFeature_SelectionPoint: [100.5, 200.3, 50.1],
   ```

### ❌ DON'T

1. **Don't hardcode coordinates in test specs**:
   ```javascript
   // ❌ Bad
   await page.click('canvas', { position: { x: 500, y: 300 } });
   
   // ✅ Good
   const clickPosition = ['CreateHoleTest_VerticalPlanarFace'];
   await holePage.executeHoleCommand({ holePosition: clickPosition }, {});
   ```

2. **Don't hardcode validation messages**:
   ```javascript
   // ❌ Bad
   await expect(toast).toHaveText('File saved.');
   
   // ✅ Good
   await expect(toast).toHaveText(testMessages.success_save);
   ```

3. **Don't use magic numbers for waits**:
   ```javascript
   // ❌ Bad
   await page.waitForTimeout(5000);
   
   // ✅ Good
   await page.waitForTimeout(testConstant.waitFor5Sec);
   ```

---

## **Quick Reference**

```javascript
// === COORDINATES ===
const { MODEL_COORDINATES } = require('../../../../testData/coordinates/model-coordinates');
const { SKETCH_COORDINATES } = require('../../../../testData/coordinates/sketch-coordinates');
const { EXPECTED_MODEL_STATES } = require('../../../../testData/coordinates/expected-model-states');

// === USERS ===
const { getTestUser } = require('../../../../testData/test-users/test-users');

// === CONSTANTS & MESSAGES ===
const testConstant = require('../../../../testData/test-constant');
const testMessages = require('../../../../testData/test-messages');

// === USAGE ===
// Coordinates
const holePosition = ['CreateHoleTest_VerticalPlanarFace'];

// Expected state
const expectedState = MODEL_COORDINATES.CreateHoleTest_SimpleHoleWithThroughBody;

// Users
const user = getTestUser('member1');

// Timing
await page.waitForTimeout(testConstant.waitFor5Sec);

// Messages
await expect(toast).toHaveText(testMessages.success_save);
```
