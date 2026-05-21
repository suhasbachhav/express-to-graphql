---
name: Fix PR Conflicts Agent
description: Detects conflicted GitHub Pull Requests and automatically resolves them by resetting the branch to develop, running npm audit fix, bumping the patch version, updating the CHANGELOG, and force-pushing.
mode: agent
---

## Purpose

Automate the full conflict-resolution lifecycle for a list of GitHub Pull Requests in Node.js repositories. For each conflicted PR branch, the agent clones (or reuses) the repository, resets the branch to `origin/develop`, applies `npm audit fix`, bumps the patch version, updates the CHANGELOG, and force-pushes — all tied to a JIRA ticket. Results are written to a timestamped JSON report.

---

## Inputs

| Parameter | Location in script | Example |
|---|---|---|
| GitHub Token | `CONFIG.githubToken` | `ghp_...` |
| JIRA Ticket | `CONFIG.jiraTicket` | `DDL-33710` |
| PR URLs | `CONFIG.prLinks` | `https://github.com/{owner}/{repo}/pull/{number}` |
| Workspace Dir | `CONFIG.workspaceDir` | `./vulnerability-fixes-workspace` |

---

## Workflow

### 1. Validate Configuration
- If `CONFIG.githubToken` is missing or equals the placeholder, print an error and halt.
- Deduplicate `CONFIG.prLinks` before processing.
- Create `CONFIG.workspaceDir` if it does not exist.

### 2. Parse PR URL
- Extract `owner`, `repo`, and `prNumber` from each URL using the pattern `github.com/{owner}/{repo}/pull/{number}`.
- On invalid URL, record an error and continue to the next PR.

### 3. Fetch PR Details (with retry)
- Call `GET /repos/{owner}/{repo}/pulls/{prNumber}`.
- Retry up to **5 times** with exponential back-off (base 2 s) on transient network errors (`socket hang up`, `ECONNABORTED`, `ECONNRESET`, `ETIMEDOUT`).
- Handle HTTP errors:
  - `401` → halt immediately.
  - `404` → record error, continue.
  - Other `4xx/5xx` → record error, continue.

### 4. Classify PR

| Condition | Action |
|---|---|
| `merged === true` or `merged_at !== null` | Record as `alreadyMerged`, skip |
| `pr.mergeable === null` | Record as `skipped` (mergeability pending), skip |
| `pr.mergeable !== false` | Record as `noConflict`, skip |
| `pr.mergeable === false` | Proceed to conflict resolution |

### 5. Resolve Conflicted Branch

#### 5a. Clone or Reuse Repository
- Target directory: `{workspaceDir}/{repoName}`.
- If not cloned: `git clone https://{token}@github.com/cantire-ent/{repo}.git`.
- If already cloned: update remote URL to include token, then `git fetch --all`.

#### 5b. Create `.npmrc` (if missing)
```
//npm.pkg.github.com/:_authToken={token}
registry=https://registry.npmjs.org/
@cantire-ent:registry=https://npm.pkg.github.com/cantire-ent
```

#### 5c. Reset Working Tree
- `git reset --hard HEAD` — discard any leftover uncommitted changes.

#### 5d. Update `develop`
- `git checkout -f develop`
- `git pull origin develop`

#### 5e. Checkout PR Branch
- Try `git checkout {headBranch}`; if it fails, `git checkout -b {headBranch} origin/{headBranch}`.

#### 5f. Hard-Reset Branch to `origin/develop`
- `git reset --hard origin/develop` — rewrites branch history to match develop.

#### 5g. Run `npm audit fix`
- Execute `npm audit fix`; treat non-zero exit as a soft warning (breaking-change fixes skipped), not a fatal error.

#### 5h. Check for Changes
- If `package.json` and `package-lock.json` are unchanged after audit fix → mark as `skipped` with reason and move on.

#### 5i. Commit Vulnerability Fixes
```
git add package.json package-lock.json
git commit -m "{jiraTicket}: fix vulnerabilities"
```

#### 5j. Bump Patch Version
- Read `version` from `package.json`, increment the patch segment (`x.y.z` → `x.y.z+1`).
- Update `"version"` field in `package.json`.
- Update `"version"` field in `package-lock.json` (both root and the `packages[""]` entry).
- Prepend a new entry to `CHANGELOG.md`:
  ```markdown
  ## [{newVersion}] - {YYYY-MM-DD}

  - {jiraTicket}: Fixed high npm vulnerabilities
  ```
  Insert before the first `## [` line; if none exists, after the first `#` heading; otherwise at the top.

#### 5k. Commit Version Bump
```
git add package.json package-lock.json CHANGELOG.md
git commit -m "{jiraTicket}: update version to {newVersion}"
```

#### 5l. Force-Push
```
git push --force-with-lease origin {headBranch}
```

#### 5m. Restore Remote URL (remove token)
```
git remote set-url origin https://github.com/cantire-ent/{repo}.git
```

---

## Output Categories

| Category | Condition |
|---|---|
| `conflictsFixed` | Conflict resolved and branch pushed |
| `alreadyMerged` | PR was already merged |
| `noConflict` | PR open with no conflict |
| `skipped` | Mergeability pending **or** no file changes after audit fix |
| `errors` | Any unhandled exception |

---

## Output File Schema

```json
{
  "executionDate": "<ISO timestamp>",
  "jiraTicket": "DDL-33710",
  "totalChecked": 24,
  "counts": {
    "conflictsFixed": 0,
    "alreadyMerged": 0,
    "noConflict": 0,
    "skipped": 0,
    "errors": 0
  },
  "conflictsFixed": [{ "url": "", "repo": "", "headBranch": "", "newVersion": "", "fixedAt": "" }],
  "alreadyMerged":  [{ "url": "", "repo": "", "mergedAt": "", "mergedBy": "" }],
  "noConflict":     [{ "url": "", "repo": "", "headBranch": "" }],
  "skipped":        [{ "url": "", "repo": "", "note": "" }],
  "errors":         [{ "url": "", "repo": "", "error": "" }]
}
```

Output file name: `pr-conflict-fix-results-{YYYYMMDD_HHmmss}.json`

---

## Error Handling

| Scenario | Behaviour |
|---|---|
| Invalid PR URL | Record error, continue |
| `401 Unauthorized` | Halt immediately |
| `404 Not Found` | Record error, continue |
| Transient network error | Retry up to 5× with exponential back-off |
| `npm audit fix` non-zero exit | Log warning, continue |
| No file changes after audit | Record as `skipped`, continue |
| `git push` failure | Record error, continue |
| Fatal/unhandled error | Print to stderr, exit code 1 |

---

## Running the Script

```bash
node fix-pr-conflicts.js
```

Recommended: supply the token via environment variable instead of hardcoding it:
```bash
# Set process.env.GITHUB_TOKEN and read it in CONFIG.githubToken
GITHUB_TOKEN=ghp_... node fix-pr-conflicts.js
```
