# Implementation Plan — Goal 3: Automated Work Item Creation

**Goal:** Feed an Agency requirements document to an AI tool and receive structured, import-ready Azure DevOps work items.
**Demo Project:** [Agency — Band & Venue Booking Platform](../agency-project-brief.md)
**Owner:** PO / TPL
**Target:** Week 5

---

## Approach

Create a **Claude Code skill** that takes a requirements document as input, applies a structured prompt with the team's work item template, and outputs work items in Azure DevOps-compatible JSON. A Python script posts them to the `agency-gig` ADO project via REST API. The workflow: `requirements.md` → AI skill → `work-items.json` → ADO import.

---

## Step-by-Step Implementation

### Step 1 — Define the work item template

Create `tools/templates/work-item-template.md` in `agency-workspace`:

```markdown
## User Story
**Title:** As a [band/venue manager/admin], I want [capability] so that [benefit]
**Description:** [Business context and detail]
**Acceptance Criteria:**
- Given [context], When [action], Then [outcome]
**Story Points:** [1, 2, 3, 5, 8, 13]
**Tags:** [feature-area] [repo: agency-gig-api | agency-gig-web | agency-gig-ui]

## Task (child of story)
**Title:** [Verb + object: e.g. "Implement BookingRequest confirmation endpoint"]
**Description:** [Technical detail]
**Acceptance Criteria:** [Technical DoD]
**Repo:** [agency-gig-api | agency-gig-web | agency-gig-ui]
**Estimated Hours:** [hours]

## Bug
**Title:** Bug: [short description]
**Steps to Reproduce:** [numbered steps]
**Expected / Actual:** [what should happen vs what happens]
**Severity:** Critical | High | Medium | Low
**Repo:** [affected repo]
```

### Step 2 — Create the Claude Code skill

Create `.claude/skills/create-work-items.md` in `agency-workspace`:

```markdown
# Skill: Create Work Items from Requirements

Given a requirements document for the Agency platform, produce structured
Azure DevOps work items following the team template.

## Instructions
1. Read the requirements document carefully
2. Identify distinct features, user-facing capabilities, and constraints
3. For each feature, create one User Story (As a band / venue manager / admin...)
4. Break each story into 2–5 child Tasks tagged with the relevant repo (agency-gig-api, agency-gig-web, agency-gig-ui)
5. Flag ambiguous requirements as open questions
6. Output JSON matching the ADO import format

## Domain context
- Users are either Bands or Venue Managers
- The booking lifecycle is: Pending → Confirmed | Declined → Completed | Cancelled
- Three repos: agency-gig-api (.NET), agency-gig-web (Next.js), agency-gig-ui (components)
- Tag each Task with the repo it belongs to

## Output format
{
  "workItems": [
    {
      "type": "User Story",
      "title": "As a band, I want to...",
      "description": "...",
      "acceptanceCriteria": "Given... When... Then...",
      "storyPoints": 0,
      "tags": "bookings agency-gig-api",
      "children": [
        {
          "type": "Task",
          "title": "Implement BookingRequest entity and migration",
          "description": "...",
          "repo": "agency-gig-api",
          "estimatedHours": 0
        }
      ]
    }
  ],
  "openQuestions": ["..."]
}
```

### Step 3 — Build the ADO import script

Create `tools/scripts/import-work-items.py`:

```python
import json, requests, sys, os
from base64 import b64encode

ADO_ORG = "agency-org"
ADO_PROJECT = "agency-gig"
ADO_PAT = os.environ["ADO_PAT"]

def create_work_item(item_type, fields, parent_id=None):
    url = (f"https://dev.azure.com/{ADO_ORG}/{ADO_PROJECT}"
           f"/_apis/wit/workitems/${item_type}?api-version=7.0")
    patch = [
        {"op": "add", "path": "/fields/System.Title",       "value": fields["title"]},
        {"op": "add", "path": "/fields/System.Description", "value": fields.get("description", "")},
        {"op": "add", "path": "/fields/Microsoft.VSTS.Common.AcceptanceCriteria",
                                                             "value": fields.get("acceptanceCriteria", "")},
        {"op": "add", "path": "/fields/System.Tags",        "value": fields.get("tags", "")},
    ]
    if fields.get("storyPoints"):
        patch.append({"op": "add", "path": "/fields/Microsoft.VSTS.Scheduling.StoryPoints",
                      "value": fields["storyPoints"]})
    if parent_id:
        patch.append({"op": "add", "path": "/relations/-", "value": {
            "rel": "System.LinkTypes.Hierarchy-Reverse",
            "url": f"https://dev.azure.com/{ADO_ORG}/_apis/wit/workItems/{parent_id}"
        }})
    token = b64encode(f":{ADO_PAT}".encode()).decode()
    resp = requests.patch(url, json=patch, headers={
        "Authorization": f"Basic {token}",
        "Content-Type": "application/json-patch+json"
    })
    resp.raise_for_status()
    return resp.json()["id"]

def import_all(path):
    data = json.load(open(path))
    for story in data["workItems"]:
        story_id = create_work_item("User Story", story)
        print(f"✓ Story #{story_id}: {story['title']}")
        for task in story.get("children", []):
            task_id = create_work_item("Task", task, parent_id=story_id)
            print(f"  ✓ Task #{task_id} [{task.get('repo','')}]: {task['title']}")
    if data.get("openQuestions"):
        print("\nOpen questions to resolve:")
        for q in data["openQuestions"]:
            print(f"  ? {q}")

if __name__ == "__main__":
    import_all(sys.argv[1])
```

### Step 4 — Pilot with an Agency requirements doc

Create `docs/requirements/booking-flow-v1.md` — a real 1–2 page spec for the Agency booking request feature. Example outline:

```markdown
# Requirements: Booking Request Flow

## Overview
Bands browsing available gig slots should be able to send a booking request
to a venue. Venues review incoming requests and confirm or decline.

## Functional Requirements
1. A band can send a booking request for any Open gig slot
2. A band cannot request a slot if they already have a confirmed booking on the same date
3. A venue receives a notification when a new request arrives
4. A venue can confirm or decline a request
5. When confirmed, the slot status changes to Booked and other pending requests for the same slot are automatically declined
6. Either party can cancel a confirmed booking up to 48 hours before the gig date

## Non-Functional Requirements
- Conflict check must complete within 200ms
- Status transitions must be atomic (no partial updates)
```

Run the skill, review the JSON, import to ADO, get PO sign-off.

### Step 5 — Track acceptance rate

PO records per sprint:
- Total AI-generated items
- Items accepted without restructuring
- Items requiring edits (log the reason)

Target: ≥ 80% acceptance by sprint 3.

---

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Claude Code skill | Convert `booking-flow-v1.md` → structured JSON |
| ADO REST API v7.0 | Create User Stories and Tasks in `agency-gig` project |
| Python + `requests` | Import script |
| ADO PAT (env var) | Auth — store in Key Vault / `.env` (never commit) |

---

## Proof of Knowledge

By completing this goal, the implementor demonstrates:
- Prompt design for structured JSON output with domain-specific schema
- ADO REST API: work item creation, parent-child hierarchy linking
- Agency domain knowledge: booking lifecycle, multi-repo task tagging
- Process design: AI-assisted workflow with human review gate

---

## Demo Scenario

> Take `docs/requirements/booking-flow-v1.md`.
> Run: `/create-work-items @docs/requirements/booking-flow-v1.md`
>
> Expected output: 4–6 User Stories with child Tasks correctly tagged to `agency-gig-api` (entity, migration, endpoint) and `agency-gig-web` (form, query hook, state management). PO reviews and accepts 80%+ without edits.

---

## Risks & Mitigations

| Risk | Mitigation |
|---|---|
| AI misses multi-repo task split | Skill prompt explicitly instructs to tag each task with its repo |
| Ambiguous requirements | AI outputs `openQuestions`; PO resolves before import |
| ADO PAT expiry | Document expiry date; set calendar reminder 1 week before |
| JSON schema drift | Add JSON schema validation before import script runs |
