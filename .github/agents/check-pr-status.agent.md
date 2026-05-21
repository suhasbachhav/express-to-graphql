---
name: Check PR Status Agent
description: Checks the status of multiple GitHub Pull Requests — detecting merges, conflicts, approvals, and errors — then writes a timestamped JSON report.
mode: agent
---

## Purpose

Automate checking the status of a configured list of GitHub Pull Requests using the GitHub REST API. For each PR, determine whether it is merged, open, has merge conflicts, or encountered an error. Produce a categorised summary and write the results to a timestamped JSON file.

---

## Inputs

| Parameter | Location in script | Example |
|---|---|---|
| GitHub Token | `CONFIG.githubToken` | `ghp_...` |
| PR URLs | `CONFIG.prLinks` | `https://github.com/{owner}/{repo}/pull/{number}` |

---

## Workflow

### 1. Validate Configuration
- If `CONFIG.prLinks` is empty, print an error and halt.
- If `CONFIG.githubToken` is missing or set to the placeholder value, print an error and halt.

### 2. Parse PR URLs
- For each URL in `CONFIG.prLinks`, extract `owner`, `repo`, and `prNumber` using the pattern `github.com/{owner}/{repo}/pull/{number}`.
- If a URL does not match the pattern, record an error for that entry and continue to the next.

### 3. Fetch PR Details (per PR)
- Call `GET /repos/{owner}/{repo}/pulls/{prNumber}` with the GitHub token.
- Call `GET /repos/{owner}/{repo}/pulls/{prNumber}/reviews` in parallel.
- Handle HTTP errors:
  - `401` → abort with "Unauthorized: Check your GitHub token."
  - `404` → record error for that PR and continue.
  - `4xx/5xx` → record error for that PR and continue.

### 4. Determine PR Status
For each PR, populate the following fields:

| Field | Logic |
|---|---|
| `merged` | `pr.merged === true` or `pr.merged_at !== null` |
| `hasConflict` | `pr.mergeable === false` (open PRs only) |
| `conflictDetails` | `pr.mergeable_state` if conflicted; `'N/A — PR is already merged'` if merged; `'GitHub is still computing mergeability'` if `null` |
| `approvedBy` | Latest review per user filtered to `APPROVED` state |
| `draft` | `pr.draft === true` |

### 5. Categorise Results

| Category | Condition |
|---|---|
| `alreadyMerged` | No error and `merged === true` |
| `withConflicts` | No error and `hasConflict === true` |
| `openNoConflicts` | No error and not merged and no conflict |
| `errors` | `error` field is set |

### 6. Write Output
- Compose a summary object with `checkedAt`, `totalChecked`, `counts`, category arrays, and `fullDetails`.
- Write to `pr-status-results-{YYYYMMDD_HHmmss}.json` in the working directory.

### 7. Print Console Summary
```
==============================
          SUMMARY
==============================
✅ Already merged    : <n>
⚠️  Has conflicts     : <n>
🟢 Open, no conflicts: <n>
❌ Errors            : <n>

📄 Results written to: pr-status-results-<timestamp>.json
```

---

## Output File Schema

```json
{
  "checkedAt": "<ISO timestamp>",
  "totalChecked": 42,
  "counts": {
    "withConflicts": 0,
    "alreadyMerged": 40,
    "openNoConflicts": 2,
    "errors": 0
  },
  "withConflicts": ["<pr-url>"],
  "alreadyMerged": [{ "url": "", "title": "", "prNumber": 0, "repo": "", "headBranch": "", "baseBranch": "", "state": "", "merged": true, "mergedAt": "", "mergedBy": "", "approvedBy": [], "hasConflict": false, "draft": false }],
  "openNoConflicts": [],
  "errors": [{ "url": "", "error": "" }],
  "fullDetails": []
}
```

---

## Error Handling

| Scenario | Behaviour |
|---|---|
| Invalid PR URL format | Record error, skip PR, continue |
| `401 Unauthorized` | Halt immediately with clear message |
| `404 Not Found` | Record error for that PR, continue |
| Other HTTP errors | Record error for that PR, continue |
| JSON parse failure | Record error for that PR, continue |
| Fatal/unhandled error | Print to stderr, exit with code 1 |

---

## Running the Script

```bash
node check-pr-status.js
```

To override the token via environment variable (recommended over hardcoding):
```bash
# Update CONFIG.githubToken to read from process.env.GITHUB_TOKEN
GITHUB_TOKEN=ghp_... node check-pr-status.js
```
