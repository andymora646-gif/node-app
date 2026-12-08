### 3. `node-app` (`README.md`)
```markdown
# Node.js Service with Jenkins CI Pipeline

A lightweight Node.js application paired with a multi-stage declarative Jenkins CI pipeline for automated builds, testing, and artifact archiving.

## Tech Stack
- **Runtime & Language:** Node.js, JavaScript
- **CI/CD:** Jenkins (Declarative Pipeline)

## Pipeline Stages
1. **Build** — Prepares the Node.js application (`index.js`).
2. **Test** — Executes automated verification checks.
3. **Artifact** — Archives fingerprinted build artifacts for traceability across builds.

## Running Locally
```bash
npm install
npm start
