# Cypress JIRA API Testing

Automated REST API test suite built with **Cypress (`v16.2.1`)** and **Axios (`v1.21.0`)** to validate **JIRA Cloud REST API v3** operations. Uses a custom server-side `cy.task('jiraRequest')` proxy architecture to bypass browser XSRF checks, paired with a modular `JiraClient` service wrapper and **GitHub Actions** CI/CD integration.

---

## 📋 Prerequisites

* [Node.js](https://nodejs.org) (v18 or higher recommended)
* npm (comes bundled with Node.js)
* An active **Atlassian / JIRA Cloud** workspace
* A valid **JIRA API Token** (generated via Atlassian Account Security settings)

---

## 🛠️ Project Structure

```text
Cypress_JIRA_API_Testing/
├── .github/
│   └── workflows/              # GitHub Actions CI/CD workflow configurations
├── cypress/
│   ├── e2e/                    # Isolated JIRA API CRUD & lifecycle test specs
│   ├── fixtures/               # Static test data and mock payloads
│   └── support/
│       ├── utils/
│       │   └── jiraClient.js   # Modular JIRA REST API v3 client wrapper
│       ├── commands.js         # Custom Cypress commands
│       └── e2e.js              # Global Cypress support configuration
├── cypress.config.js           # Cypress configuration & Node `jiraRequest` task setup
├── cypress.env.json            # Local environment variables (credentials & project key)
└── package.json                # Project dependencies (cypress ^16.2.1, axios ^1.21.0)
```

---

## 🚀 Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd Cypress_JIRA_API_Testing
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure Environment Variables:**
   Create or update `cypress.env.json` in the project root with your JIRA Cloud credentials (note that `JIRA_BASE_URL` takes only your subdomain, e.g., `yourcompany` for `https://atlassian.net`):
   ```json
   {
     "JIRA_BASE_URL": "your-subdomain",
     "JIRA_USER_EMAIL": "your-email@example.com",
     "JIRA_API_TOKEN": "your-jira-api-token",
     "JIRA_PROJECT_KEY": "PROJ"
   }
   ```
   > ⚠️ **Security Note:** Never commit real API tokens to version control. Ensure `cypress.env.json` is listed in `.gitignore` and configure these four keys as **GitHub Secrets** for CI runs.

---

## ▶️ Running the Tests

Since `package.json` uses the default `test` placeholder script, run Cypress directly via `npx`:

* **Run all API tests in headless mode:**
  ```bash
  npx cypress run
  ```

* **Open the Cypress Test Runner (Interactive UI):**
  ```bash
  npx cypress open
  ```

---

## 🏗️ Architecture & Key Features

* **Server-Side Task Execution (`cy.task('jiraRequest')`):** Routes Axios HTTP requests through Cypress's Node backend (`cypress.config.js`) rather than the browser network layer, eliminating browser XSRF token restrictions on JIRA POST/PUT/DELETE calls.
* **Modular `JiraClient` (`cypress/support/utils/jiraClient.js`):** Encapsulates Base64 Basic Auth initialization (`cy.env()`), custom Cypress command logging (`Cypress.log`), and reusable API methods:
  * `createIssue(projectKey, summary, issueType)`
  * `getIssue(issueKey)`
  * `updateIssue(issueKey, fields)`
  * `getTransitions(issueKey)` & `transitionIssue(issueKey, transitionId)`
  * `deleteIssue(issueKey)`

---

## 🧪 Test Coverage

The test suite validates end-to-end isolated JIRA issue operations against `/rest/api/3/issue`:

| Test Case | Method & Endpoint | Validation & Assertions |
| :--- | :--- | :--- |
| **TC - 01** | `POST /rest/api/3/issue` | Creates a `Task` with a dynamic timestamped summary; verifies `201 Created`, `id`, `self` URL, and project key prefix. |
| **TC - 02** | `GET /rest/api/3/issue/{key}` | Fetches the newly created ticket; asserts `200 OK`, matching project key, summary, and initial `To Do` status. |
| **TC - 03** | `PUT /rest/api/3/issue/{key}` | Updates the issue summary; asserts `204 No Content` and performs a follow-up `GET` to confirm persistence. |
| **TC - 04** | `DELETE /rest/api/3/issue/{key}` | Deletes the test ticket; asserts `204 No Content` and verifies a subsequent `GET` returns `404 Not Found`. |

---

## ⚙️ CI/CD Integration

This repository includes a **GitHub Actions** workflow under `.github/workflows/` to automatically run the Cypress API suite on push and pull request events.
