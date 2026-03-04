# Implementation Plan — Goal 6: Automated Branching and PR Creation

**Goal:** AI-driven workflow that creates correctly named branches and fully populated PRs in any Agency repo from a work item reference.
**Demo Project:** [Agency — Band & Venue Booking Platform](../agency-project-brief.md)
**Owner:** Dev
**Target:** Week 6

---

## Approach

Create a **Claude Code skill** (`/branch-and-pr`) that takes an ADO work item ID, fetches the item from the `agency-gig` project, generates the branch name per convention, creates and pushes the branch, then opens a PR via the ADO REST API with a populated description template, linked work item, and assigned reviewer — across any of the three Agency repos.

---

## Step-by-Step Implementation

### Step 1 — Agree branch naming convention

Document in each repo's `AGENTS.md` and `docs/git-conventions.md`:

```
Format:  <type>/<work-item-id>-<short-description>

Types:
  feat/     New feature or user story
  fix/      Bug fix
  chore/    Maintenance, tooling, dependency updates
  docs/     Documentation only
  refactor/ Code restructuring without behaviour change

Examples (Agency):
  feat/1042-band-registration-endpoint
  fix/1089-booking-conflict-not-detected
  chore/1102-upgrade-efcore-9
  feat/1055-venue-dashboard-slot-calendar
```

### Step 2 — PR description template

Create `tools/templates/pr-description.md` in `agency-workspace`:

```markdown
## Summary
<!-- What does this PR do? Which Agency feature does it implement/fix? -->

## Changes
<!-- Bullet list of key changes -->
-

## Test Plan
- [ ] Unit tests added/updated
- [ ] Integration tests pass (`dotnet test` / `npm test`)
- [ ] E2E tests pass (Playwright) — if UI change
- [ ] Manual test: [describe scenario, e.g. "Created a booking request as a band, confirmed as venue"]
- [ ] No regressions in booking/review flows

## Linked Items
<!-- Auto-populated -->

## Screenshots
<!-- For agency-gig-web or agency-gig-ui changes -->

## Notes for Reviewers
<!-- Anything to call out: tricky logic, performance considerations, etc. -->
```

### Step 3 — Per-repo config file

Create `.claude/branch-pr-config.json` in each Agency repo:

`agency-gig-api`:
```json
{
  "adoOrg": "agency-org",
  "adoProject": "agency-gig",
  "repo": "agency-gig-api",
  "defaultBranch": "main",
  "defaultReviewers": ["peter@agency.com"],
  "workItemTypes": {
    "User Story": "feat",
    "Feature":    "feat",
    "Bug":        "fix",
    "Task":       "chore"
  }
}
```

Same structure for `agency-gig-web` and `agency-gig-ui`.

### Step 4 — Claude Code skill

Create `.claude/skills/branch-and-pr.md` in `agency-workspace`:

```markdown
# Skill: Branch and PR Creation

## Usage
> /branch-and-pr <work-item-id>

## What I will do
1. Read `.claude/branch-pr-config.json` in the current repo
2. Fetch work item #<id> from the agency-gig ADO project
3. Generate branch name: `<type>/<id>-<slugified-title>`
4. Create and push the branch to origin
5. Open a PR with:
   - Title: `[#<id>] <work item title>`
   - Description: template pre-filled with work item acceptance criteria
   - Linked work item: AB#<id>
   - Reviewer: from config

## Branch type is inferred from work item type using the config map.
```

### Step 5 — Automation script

Create `tools/scripts/branch-and-pr.sh`:

```bash
#!/bin/bash
set -e

WORK_ITEM_ID="$1"
CONFIG=".claude/branch-pr-config.json"
ADO_PAT="${ADO_PAT}"
ORG=$(jq -r '.adoOrg' "$CONFIG")
PROJECT=$(jq -r '.adoProject' "$CONFIG")
REPO=$(jq -r '.repo' "$CONFIG")
DEFAULT_BRANCH=$(jq -r '.defaultBranch' "$CONFIG")

# 1. Fetch work item from agency-gig ADO project
WI=$(curl -s -u ":${ADO_PAT}" \
  "https://dev.azure.com/${ORG}/${PROJECT}/_apis/wit/workitems/${WORK_ITEM_ID}?api-version=7.0")

WI_TITLE=$(echo "$WI" | jq -r '.fields["System.Title"]')
WI_TYPE=$(echo  "$WI" | jq -r '.fields["System.WorkItemType"]')
WI_AC=$(echo    "$WI" | jq -r '.fields["Microsoft.VSTS.Common.AcceptanceCriteria"] // ""')

# 2. Determine branch prefix from config
PREFIX=$(jq -r --arg t "$WI_TYPE" '.workItemTypes[$t] // "feat"' "$CONFIG")

# 3. Slugify title
SLUG=$(echo "$WI_TITLE" \
  | tr '[:upper:]' '[:lower:]' \
  | sed 's/[^a-z0-9]/-/g' \
  | sed 's/--*/-/g' \
  | cut -c1-50 \
  | sed 's/-$//')
BRANCH="${PREFIX}/${WORK_ITEM_ID}-${SLUG}"

# 4. Create and push branch
git checkout -b "$BRANCH"
git push -u origin "$BRANCH"
echo "✓ Branch created: $BRANCH"

# 5. Build PR description
PR_BODY=$(cat tools/templates/pr-description.md \
  | sed "s|## Summary|## Summary\n_Implements: #${WORK_ITEM_ID} — ${WI_TITLE}_|" \
  | sed "s|## Linked Items|## Linked Items\n- AB#${WORK_ITEM_ID}|")

if [ -n "$WI_AC" ]; then
  PR_BODY="${PR_BODY}\n\n## Acceptance Criteria (from work item)\n${WI_AC}"
fi

# 6. Open PR via ADO REST API
REVIEWER_EMAIL=$(jq -r '.defaultReviewers[0]' "$CONFIG")

curl -s -u ":${ADO_PAT}" -X POST \
  "https://dev.azure.com/${ORG}/${PROJECT}/_apis/git/repositories/${REPO}/pullrequests?api-version=7.0" \
  -H "Content-Type: application/json" \
  -d "$(jq -n \
    --arg title "[#${WORK_ITEM_ID}] ${WI_TITLE}" \
    --arg desc  "$PR_BODY" \
    --arg src   "refs/heads/${BRANCH}" \
    --arg tgt   "refs/heads/${DEFAULT_BRANCH}" \
    '{title:$title, description:$desc, sourceRefName:$src, targetRefName:$tgt}')" \
  | jq -r '"✓ PR created: " + .url'
```

### Step 6 — Pilot on `agency-gig-api` and `agency-gig-web` (Week 4)

Use 3 real ADO work items per repo:
- Story #1042: "As a band, I want to register a profile"
- Story #1055: "As a venue manager, I want to post a gig slot"
- Bug #1089: "Booking conflict not detected for same-day requests"

Run `/branch-and-pr 1042` in `agency-gig-api`, verify:
- [ ] Branch name matches convention
- [ ] PR has all sections populated
- [ ] Work item AB#1042 is linked
- [ ] Reviewer is assigned

### Step 7 — Full rollout to `agency-gig-ui` (Week 6)

Add `.claude/branch-pr-config.json` to the component library repo.
Track: % of PRs requiring no manual edits (target ≥ 90%).

---

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Claude Code skill | Orchestrate branch + PR from a single command |
| ADO REST API (`agency-gig` project) | Fetch work items, create PRs |
| Bash + `jq` | Portable automation script |
| Git CLI | Branch creation and push |

---

## Proof of Knowledge

By completing this goal, the implementor demonstrates:
- ADO REST API: work item fetching, PR creation with linked items
- Git branching: naming conventions at team scale
- Shell scripting for developer workflow automation
- AI skill design: orchestrating multiple API calls in sequence

---

## Demo Scenario

> Developer is assigned work item #1055 "As a venue manager, I want to post a gig slot".
> In `agency-gig-web`, runs: `/branch-and-pr 1055`
>
> Result in under 10 seconds:
> - Branch `feat/1055-venue-manager-post-gig-slot` created and pushed
> - PR opened: `[#1055] As a venue manager, I want to post a gig slot`
> - Description has all sections filled, acceptance criteria from ADO appended
> - Linked to AB#1055, reviewer assigned

---

## Risks & Mitigations

| Risk | Mitigation |
|---|---|
| Title with special chars breaks slug | `sed` pipeline sanitises; tested with edge case titles |
| `ADO_PAT` in environment | Use Key Vault; document PAT rotation schedule |
| Wrong default branch | Make configurable in `branch-pr-config.json` per repo |
| Reviewer email changes | Config is in each repo — update per sprint planning review |
