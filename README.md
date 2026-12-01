# Cypress JIRA API Testing

Automated REST API testing framework built with **Cypress** to validate **JIRA API** endpoints (such as issue creation, retrieval, updates, and deletion), integrated with **GitHub Actions** for continuous integration.

---

## 📋 Prerequisites

Before running this project, ensure you have the following installed and configured:
* [Node.js](https://nodejs.org) (v16 or higher recommended)
* npm (comes bundled with Node.js)
* An active Atlassian / JIRA Cloud account
* A valid **JIRA API Token** (generated from your Atlassian Account Security settings)

---

## 🛠️ Project Structure

```text
Cypress_JIRA_API_Testing/
├── .github/
│   └── workflows/          # GitHub Actions CI/CD workflow configurations
├── cypress/
│   ├── e2e/                # JIRA API test specs (GET, POST, PUT, DELETE)
│   ├── fixtures/           # Test payloads and static mock data
│   └── support/            # Custom Cypress commands and global configurations
├── cypress.config.js       # Main Cypress configuration file
├── cypress.env.json        # Environment variables (credentials, tokens, base URLs)
└── package.json            # Project dependencies and test scripts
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
   Update `cypress.env.json` in the root directory with your JIRA instance details:
   ```json
   {
     "jiraBaseUrl": "https://atlassian.net",
     "jiraEmail": "your-email@example.com",
     "jiraApiToken": "your-jira-api-token",
     "projectKey": "PROJ"
   }
   ```
   > ⚠️ **Security Note:** Avoid committing real API tokens or sensitive credentials to a public repository. Use GitHub Secrets for CI runs and add `cypress.env.json` to `.gitignore` if it contains live credentials.

---

## ▶️ Running the Tests

* **Run all API tests in headless mode (CLI):**
  ```bash
  npx cypress run
  ```

* **Open the Cypress Test Runner (Interactive UI):**
  ```bash
  npx cypress open
  ```

*(If you have custom scripts defined in `package.json`, you can also run `npm test`.)*

---

## 🧪 Test Coverage

This suite automates end-to-end API validation for JIRA resources using `cy.request()`, covering:
* **Authentication & Authorization:** Validating Basic Auth headers using email and API token.
* **Issue Lifecycle (CRUD):**
  * `POST /rest/api/3/issue` — Create new JIRA issues/bugs.
  * `GET /rest/api/3/issue/{issueIdOrKey}` — Fetch and verify issue details and status codes.
  * `PUT /rest/api/3/issue/{issueIdOrKey}` — Update issue summary, description, or priority.
  * `DELETE /rest/api/3/issue/{issueIdOrKey}` — Clean up test issues after execution.
* **Schema & Response Validation:** Asserting HTTP status codes (`200`, `201`, `204`, `400`, `401`), response payloads, and headers.

---

## ⚙️ CI/CD Integration

This repository includes a **GitHub Actions** workflow under `.github/workflows/` to automatically trigger API test suites on push or pull request events. 

To run in CI, ensure your JIRA credentials are stored in **Settings → Secrets and variables → Actions** in your GitHub repository.
