# CI/CD Pipeline (GitLab) - Playwright Notes

## What is CI/CD?

**CI (Continuous Integration)**
- Frequently integrate code into a shared repository.
- Every code change is validated by running automated tests.

**CD (Continuous Delivery/Deployment)**
- After successful validation, the application can be delivered or deployed.

---

# Why CI/CD is used?

Without CI/CD:

Developer/Tester
↓
Push Code
↓
Nobody knows if automation is broken

With CI/CD:

Developer/Tester
↓
Push Code
↓
Pipeline Runs
↓
Automation Executes
↓
Reports Generated
↓
Merge Decision

---

# GitLab Pipeline

A pipeline is an automated workflow that executes predefined steps whenever it is triggered.

Example:

```
Create MR
      ↓
Run Pipeline
      ↓
Execute Playwright Tests
      ↓
Generate Reports
      ↓
Merge
```

---

# Stage

A **stage** is a phase of the pipeline.

Example:

```yaml
stages:
  - test
```

Meaning:

```
Pipeline
   ↓
Test Stage
```

A project may contain multiple stages:

```yaml
stages:
  - build
  - test
  - deploy
```

Flow:

```
Build
  ↓
Test
  ↓
Deploy
```

---

# Important Doubt

### Is Stage same as Environment?

**No.**

| Stage | Environment |
|--------|-------------|
| Pipeline activity | Application location |
| build | dev |
| test | qa |
| deploy | prod |

Example:

```
Pipeline
   ↓
Test Stage
   ↓
Run Playwright Tests
   ↓
Against QA Environment
```

Stage = What to do

Environment = Where to do

---

# Job

A job is an individual task executed inside a stage.

Example:

```yaml
playwright-tests:
  stage: test
```

Here,

```
Stage
 ↓
test

Job
 ↓
playwright-tests
```

Job name can be anything:

- playwright-tests
- automation-tests
- smoke-tests

---

# Script

Script contains commands executed by GitLab Runner.

Example:

```yaml
script:
  - npm install
  - npx playwright install
  - npx playwright test
```

Meaning:

1. Install dependencies
2. Install Playwright browsers
3. Execute Playwright tests

Same commands we run locally.

---

# Artifacts

Artifacts are files generated during pipeline execution and stored by GitLab after the job finishes.

Examples:

- HTML Report
- Allure Report
- Screenshots
- Videos
- Traces

Example:

```yaml
artifacts:
  when: always

  paths:
    - playwright-report/
    - allure-results/
    - test-results/
```

Meaning:

After execution, GitLab saves these folders so they can be downloaded later.

---

# Why Artifacts?

Without artifacts:

```
Pipeline Failed
```

No information available.

With artifacts:

```
Pipeline Failed
      ↓
Open Allure Report
      ↓
Download Screenshot
      ↓
Download Video
      ↓
Download Trace
      ↓
Find Root Cause
```

---

# Company Workflow (My Project)

Current workflow:

```
Create Feature Branch
        ↓
Develop Automation Script
        ↓
Create Merge Request
        ↓
Reviewer Reviews Code
        ↓
Go to Pipeline
        ↓
New Pipeline
        ↓
Select Branch / MR Branch
        ↓
Run Pipeline
        ↓
Pipeline Pass
        ↓
Merge
```

After pipeline completion:

- Email with failed test list
- Allure Report link
- Artifacts
    - Screenshots
    - Videos
    - Traces

---

# Important Doubt

### Do we create a new pipeline for every script?

**No.**

We only trigger the **existing pipeline**.

Example:

Already present in repository:

```
.gitlab-ci.yml
```

When we click:

```
Pipeline
    ↓
New Pipeline
    ↓
Select Branch
    ↓
Run
```

GitLab executes the existing pipeline configuration on our selected branch.

We are **not creating a new pipeline configuration**.

---

# Industry Workflow

## Scenario 1 - MR Validation Pipeline ⭐⭐⭐⭐⭐

```
Feature Branch
      ↓
Create MR
      ↓
Pipeline
      ↓
Run Automation
      ↓
Pass
      ↓
Merge
```

Purpose:
Validate new code before merge.

---

## Scenario 2 - Scheduled Regression Pipeline ⭐⭐⭐⭐

```
Nightly Schedule
        ↓
Pipeline
        ↓
Execute Full Regression
        ↓
Generate Report
```

Purpose:
Validate complete application stability.

---

# Company vs Other Companies

### My Company

```
Create MR
      ↓
Reviewer
      ↓
Manually Run Pipeline
      ↓
Merge
```

### Many Companies

```
Create MR
      ↓
Pipeline Starts Automatically
      ↓
Review
      ↓
Merge
```

Both approaches are common in the industry.

---

# Final .gitlab-ci.yml

```yaml
stages:
  - test

playwright-tests:
  stage: test

  script:
    - npm install
    - npx playwright install
    - npx playwright test

  artifacts:
    when: always

    paths:
      - playwright-report/
      - allure-results/
      - test-results/
```

---

# Interview Questions

### What is CI/CD?

CI/CD automates code validation, testing and deployment.

---

### What is a pipeline?

A pipeline is an automated workflow that executes predefined jobs whenever it is triggered.

---

### What is a stage?

A stage is a phase of the pipeline such as build, test or deploy.

---

### What is a job?

A job is an individual task executed inside a stage.

---

### What is script?

The list of commands executed by GitLab Runner.

---

### What are artifacts?

Artifacts are output files generated during pipeline execution, such as HTML reports, Allure reports, screenshots, videos and traces.

---

### Explain your project's CI/CD workflow.

In our project, automation changes are developed on feature branches. After creating an MR and code review, a GitLab pipeline is manually triggered on the MR branch. The pipeline executes Playwright tests, generates Allure reports and uploads artifacts such as screenshots, videos and traces. Once the pipeline passes and approvals are complete, the MR is merged.


Suppose you create a Merge Request.

You click:

```
Run Pipeline
```

What actually happens?

### Step 1: Pipeline starts

```
GitLab
 ↓
Pipeline created
```

The pipeline reads your:

```
.gitlab-ci.yml
```

* * * * *

### Step 2: Pipeline checks stages

Suppose:

```
stages:
  - test
```

GitLab understands:

```
Pipeline
  ↓
TEST STAGE
```

* * * * *

### Step 3: Pipeline finds the job

```
playwright-tests:
  stage: test
```

GitLab understands:

```
TEST STAGE
     ↓
playwright-tests JOB
```

* * * * *

### Step 4: Runner takes the job

```
GitLab
   ↓
Assign Job
   ↓
GitLab Runner
```

Runner prepares an environment.

For example:

```
Linux Machine / Docker Container
```

* * * * *

### Step 5: Runner executes script

```
script:
  - npm install
  - npx playwright install
  - npx playwright test
```

Runner actually runs:

```
npm install
     ↓
npx playwright install
     ↓
npx playwright test
```

* * * * *

### Step 6: Test results are generated

```
Playwright Tests
       ↓
Screenshots
Videos
Trace
Allure Results
```

* * * * *

### Step 7: Artifacts are saved

```
artifacts:
  paths:
    - playwright-report/
    - allure-results/
    - test-results/
```

GitLab saves these files.

* * * * *

YOUR COMPLETE FLOW
==================

This is probably the easiest way to understand your actual company pipeline:

```
                    YOU
                     │
                     ▼
              Push Code / MR
                     │
                     ▼
               START PIPELINE
                     │
                     ▼
        ┌────────────────────────┐
        │       PIPELINE         │
        │  (Complete workflow)   │
        └───────────┬────────────┘
                    │
                    ▼
        ┌────────────────────────┐
        │         STAGE          │
        │         TEST           │
        │   (Major phase)        │
        └───────────┬────────────┘
                    │
                    ▼
        ┌────────────────────────┐
        │          JOB           │
        │   playwright-tests     │
        │   (Specific task)      │
        └───────────┬────────────┘
                    │
                    ▼
        ┌────────────────────────┐
        │         RUNNER         │
        │  Machine doing work    │
        └───────────┬────────────┘
                    │
                    ▼
        ┌────────────────────────┐
        │         SCRIPT         │
        │                        │
        │ npm install            │
        │ playwright install     │
        │ playwright test        │
        └───────────┬────────────┘
                    │
                    ▼
              TEST EXECUTION
                    │
                    ▼
                ARTIFACTS
```

Your `.gitlab-ci.yml` again
===========================

```
stages:
  - test

playwright-tests:
  stage: test

  script:
    - npm install
    - npx playwright install
    - npx playwright test

  artifacts:
    when: always

    paths:
      - playwright-report/
      - allure-results/
      - test-results/
```

Read it like English:

> **Pipeline has a TEST stage. Inside the TEST stage, there is a job called playwright-tests. A Runner picks up this job and executes the commands written under script. After execution, it saves the reports and results as artifacts.**

🔥 **This is the complete concept.**

* * * * *

One-line memory trick
=====================

| Term | Think of it as |
| --- | --- |
| **CI/CD** | Complete automation system |
| **Pipeline** | Complete workflow |
| **Stage** | Major phase |
| **Job** | Specific task |
| **Script** | Commands/instructions |
| **Runner** | Machine/agent doing the work |
| **Artifact** | Output saved after execution |


Based on what you described, the flow is approximately:

```
Feature Branch
     ↓
Developer/Tester pushes code
     ↓
CI Pipeline runs
     ↓
Tests / Validation
     ↓
Code Review
     ↓
Merge into DEV branch
     ↓
────────────────────────
        DEV Environment
────────────────────────
     ↓
Weekly release
     ↓
Merge/Push to QA branch
     ↓
Deploy to QA Environment
────────────────────────
     ↓
Monthly release
     ↓
Merge/Push to PROD branch
     ↓
Deploy to Production
```

How CI and CD fit into your company flow
----------------------------------------

### 🔵 CI part

```
Feature Branch
      ↓
Code Push
      ↓
Pipeline runs
      ↓
Tests execute
      ↓
Validation passes
      ↓
Reviewer approves
      ↓
Merge into DEV branch
```

This is primarily **CI** because you are continuously integrating code changes and validating them before merging.

* * * * *

### 🟢 CD part

After the code is merged and promoted through environments:

```
DEV
 ↓
Weekly
 ↓
QA
 ↓
Monthly
 ↓
PROD
```

This is the **release/deployment side**, which falls under **CD**.

So in your company:

```
CI = Feature Branch → Test → Review → Merge to DEV

CD = DEV → QA → PROD
```

<img width="2987" height="545" alt="image" src="https://github.com/user-attachments/assets/db1ffbee-60e6-4186-8cf2-9aa6d446e5ce" />

```
```

<img width="1592" height="1665" alt="image" src="https://github.com/user-attachments/assets/4f3f857f-f63a-4f70-9310-16825226c369" />

```
```

<img width="1577" height="1622" alt="image" src="https://github.com/user-attachments/assets/0584d1cf-d4b6-4eb9-b878-17a29083c825" />

```
```
<img width="1525" height="557" alt="image" src="https://github.com/user-attachments/assets/54fd579e-5a6a-4f7a-b7a7-5e47cfa365b5" />
