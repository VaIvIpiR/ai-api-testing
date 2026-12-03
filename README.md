# AI API Testing — Swagger Petstore v3 Regression

Automated end-to-end CRUD API regression suite for the public **Swagger Petstore v3** API (`https://petstore3.swagger.io/api/v3`).

## What Is Covered
The Postman v2.1 collection (`collections/petstore-collection.json`) executes a self-contained CRUD lifecycle with dynamically generated test data (`petId`, `petName`, `photoUrl`) and cleans up after itself:

1. **Create Pet** (`POST /pet`) — generates a unique `petId` in pre-request script, creates a new pet, validates status 200, JSON schema, and payload consistency.
2. **Get Pet (After Create)** (`GET /pet/{petId}`) — retrieves the created pet and verifies persistence.
3. **Update Pet** (`PUT /pet`) — updates `name` and `status` (`available` -> `pending`), validates response schema and updated fields.
4. **Get Pet (After Update)** (`GET /pet/{petId}`) — verifies that updates were persisted.
5. **Delete Pet** (`DELETE /pet/{petId}`) — deletes the created test record and verifies confirmation response.
6. **Verify Deletion** (`GET /pet/{petId}`) — verifies HTTP 404 (`Pet not found`).

## Repository Structure
```text
.
├── collections/
│   └── petstore-collection.json   # Postman v2.1 CRUD collection
├── results/
│   └── .gitkeep                   # JSON Newman run outputs (ignored in git)
├── reports/
│   └── .gitkeep                   # HTML Newman reports (ignored in git)
├── .gitignore
└── README.md
```

## How to Run Locally
Requires Node.js 20+ and Newman 6:

```bash
npm install -g newman@6
newman run collections/petstore-collection.json \
  --reporters cli,json \
  --reporter-json-export results/newman-report.json
```



## CI/CD & Live HTML Report
The GitHub Actions workflow `.github/workflows/newman.yml` (**API regression (Newman)**):
- Runs automatically on pushes to `main` (when `collections/**` or `.github/workflows/newman.yml` changes) and manually via `workflow_dispatch`.
- Executes the collection with **Node.js 20**, **Newman 6**, and **newman-reporter-htmlextra**.
- Uploads both JSON (`newman-json-report`) and HTML (`newman-html-report`) artifacts on every run.
- Publishes the latest HTML report to GitHub Pages even if assertions fail:
  **https://vaivipir.github.io/ai-api-testing/**


## Weekly Schedule & Jira Gate
The workflow runs automatically every **Monday at 07:00 UTC** (`cron: "0 7 * * 1"`), gated by Jira Cloud (`https://vaivipir1.atlassian.net`, project `SCRUM`):
- The `jira-gate` job verifies authentication via `/rest/api/3/myself` (fails loudly if secrets are missing or authentication is invalid) and queries `/rest/api/3/search/jql` for tickets with label `api-testing` in status `Ready for QA`.
- If matching tickets are found, they are listed with links in the GitHub Actions run summary and Newman regression runs followed by GitHub Pages publication.
- If no matching tickets exist, both `newman` and `publish-report` are skipped.
- Pushes to `main` and manual runs with `jira_gate = false` bypass Jira and run regression directly; manual runs with `jira_gate = true` test the full Jira gate logic.
- Required repository secrets: `JIRA_EMAIL` (Atlassian account email) and `JIRA_API_TOKEN` (classic API token without scopes).
