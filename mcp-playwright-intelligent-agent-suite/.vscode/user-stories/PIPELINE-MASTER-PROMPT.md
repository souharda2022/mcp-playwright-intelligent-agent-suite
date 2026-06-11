# Pipeline Master Prompt — How to Start

## What You Need To Do

Place the PDF file inside the project folder first.
Then open Cline chat and type one message using the template below.
That is all. Cline will handle everything automatically.

---

## TEMPLATE

```
Run complete QA pipeline.

PDF      : [PDF file path — e.g., docs/banking-usecase.pdf]
APP_URL  : [e.g., http://myapp.com/login]
USERNAME : [e.g., admin@company.com]
PASSWORD : [e.g., SecurePass@123]
GIT_REPO : [e.g., http://192.168.1.15/qa/my-project]
```

---

## EXAMPLE

```
Run complete QA pipeline.

PDF      : docs/fund-transfer-usecase.pdf
APP_URL  : http://ai4bigdata.net/demo/#/login
USERNAME : testuser@company.com
PASSWORD : Test@123
GIT_REPO : http://192.168.1.15/qa/fund-transfer
```

---

## What Cline Will Do Automatically

Step 1 — Reads the PDF and generates User Story, Test Data, QA Prompt files
Step 2 — Navigates the app and creates a comprehensive Test Plan
Step 3 — Executes each scenario in a real browser and generates Playwright scripts
Step 4 — Runs all tests and heals any failures automatically
Step 5 — Compiles the final QA report
Step 6 — Commits and pushes everything to Git

You do not need to do anything after sending the initial message.

---

## If Context Limit Is Reached

Cline will detect when the context window is nearly full.
It will save the pipeline state and print a RESUME PROMPT in the chat.
Copy that prompt and paste it into a new Cline chat to continue.
No work will be lost. The pipeline resumes from exactly where it stopped.
