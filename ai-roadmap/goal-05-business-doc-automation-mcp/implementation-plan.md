# Implementation Plan — Goal 5: Business Documentation Automation via MCPs

**Goal:** Auto-generate release notes and changelogs on every Agency PR merge — enforced via pipeline gate.
**Demo Project:** [Agency — Band & Venue Booking Platform](../agency-project-brief.md)
**Owner:** DevOps / Dev
**Target:** Week 6

---

## Approach

Build a **custom MCP server** (`mcp-doc-server`) that exposes a `generate_release_notes` tool. The Azure DevOps pipeline for each Agency repo calls it at merge time, passing the PR diff and linked work items. The MCP calls Claude, receives structured release notes, and writes the artifact to the pipeline. A gate blocks the merge if the artifact is missing.

---

## Step-by-Step Implementation

### Step 1 — Scaffold the MCP server

In `agency-workspace`:

```bash
mkdir mcp-doc-server && cd mcp-doc-server
npm init -y
npm install @anthropic-ai/sdk @modelcontextprotocol/sdk zod
```

### Step 2 — Implement `generate_release_notes` tool

Create `mcp-doc-server/src/index.ts`:

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import Anthropic from "@anthropic-ai/sdk";
import { z } from "zod";

const server = new McpServer({ name: "agency-doc-automation", version: "1.0.0" });
const client = new Anthropic();

server.tool(
  "generate_release_notes",
  "Generate release notes from a merged Agency PR",
  {
    repo: z.enum(["agency-gig-api", "agency-gig-web", "agency-gig-ui"])
          .describe("Which Agency repo this PR belongs to"),
    prTitle: z.string().describe("Pull request title"),
    prDescription: z.string().describe("Pull request description"),
    linkedWorkItems: z.array(z.object({
      id: z.number(),
      type: z.string(),
      title: z.string(),
    })).describe("ADO work items linked to the PR"),
    diffSummary: z.string().describe("git diff --stat output"),
  },
  async ({ repo, prTitle, prDescription, linkedWorkItems, diffSummary }) => {
    const repoContext: Record<string, string> = {
      "agency-gig-api": "backend .NET 9 REST API (bands, venues, bookings, reviews)",
      "agency-gig-web": "Next.js 15 frontend (Band Portal and Venue Dashboard)",
      "agency-gig-ui":  "shared React component library (design system)",
    };

    const workItemsList = linkedWorkItems
      .map(wi => `- [${wi.type} #${wi.id}] ${wi.title}`)
      .join("\n");

    const message = await client.messages.create({
      model: "claude-sonnet-4-6",
      max_tokens: 1024,
      messages: [{
        role: "user",
        content: `Generate release notes for a merged PR to the Agency platform.

Repo: ${repo} — ${repoContext[repo]}
PR: ${prTitle}
Description: ${prDescription}

Linked Work Items:
${workItemsList || "None"}

Files Changed:
${diffSummary}

Format:
## What's New
[User-facing features, business-readable, no jargon]

## Bug Fixes
[Resolved issues, if any]

## Technical Changes
[Infrastructure, refactoring, dependency updates]

Be concise. "What's New" must be understandable by a non-developer.`,
      }],
    });

    const text = message.content[0].type === "text" ? message.content[0].text : "";
    return { content: [{ type: "text", text }] };
  }
);

async function main() {
  await server.connect(new StdioServerTransport());
}
main();
```

### Step 3 — Pipeline invocation script

Create `tools/scripts/generate-release-notes.sh`:

```bash
#!/bin/bash
set -e

REPO="$1"          # e.g. agency-gig-api
PR_ID="$2"
ADO_PAT="$3"

ORG="agency-org"
PROJECT="agency-gig"

# Fetch PR details
PR=$(curl -s -u ":${ADO_PAT}" \
  "https://dev.azure.com/${ORG}/${PROJECT}/_apis/git/repositories/${REPO}/pullRequests/${PR_ID}?api-version=7.0")

PR_TITLE=$(echo "$PR" | jq -r '.title')
PR_DESC=$(echo "$PR" | jq -r '.description // ""')

# Fetch linked work items
WORK_ITEMS=$(curl -s -u ":${ADO_PAT}" \
  "https://dev.azure.com/${ORG}/${PROJECT}/_apis/git/repositories/${REPO}/pullRequests/${PR_ID}/workitems?api-version=7.0" \
  | jq '[.value[] | {id: .id, type: "Work Item", title: .title}]')

DIFF_SUMMARY=$(git diff --stat HEAD~1 HEAD)

# Call MCP server
node mcp-doc-server/dist/index.js <<EOF > "${BUILD_ARTIFACTSTAGINGDIRECTORY}/release-notes.md"
{
  "method": "tools/call",
  "params": {
    "name": "generate_release_notes",
    "arguments": {
      "repo": "${REPO}",
      "prTitle": "${PR_TITLE}",
      "prDescription": "${PR_DESC}",
      "linkedWorkItems": ${WORK_ITEMS},
      "diffSummary": "${DIFF_SUMMARY}"
    }
  }
}
EOF

echo "##vso[task.setvariable variable=DOCS_GENERATED]true"
echo "Release notes written to artifact."
```

### Step 4 — Azure DevOps pipeline integration

Add to each Agency repo's `azure-pipelines.yml`:

```yaml
stages:
  - stage: Documentation
    displayName: Generate Documentation
    dependsOn: Build
    jobs:
      - job: GenerateReleaseDocs
        displayName: Auto-generate release notes
        steps:
          - task: NodeTool@0
            inputs:
              versionSpec: '20.x'

          - script: cd mcp-doc-server && npm ci && npm run build
            displayName: Build MCP doc server

          - script: |
              bash tools/scripts/generate-release-notes.sh \
                "$(Build.Repository.Name)" \
                "$(System.PullRequest.PullRequestId)" \
                "$(ADO_PAT)"
            displayName: Generate release notes
            env:
              ADO_PAT: $(ADO_PAT)
              ANTHROPIC_API_KEY: $(ANTHROPIC_API_KEY)

          - task: PublishBuildArtifacts@1
            inputs:
              PathtoPublish: '$(Build.ArtifactStagingDirectory)'
              ArtifactName: 'release-docs'

  - stage: DocsGate
    displayName: Documentation Gate
    dependsOn: Documentation
    jobs:
      - job: ValidateDocs
        steps:
          - script: |
              if [ ! -f "$(Pipeline.Workspace)/release-docs/release-notes.md" ]; then
                echo "##vso[task.logissue type=error]Release notes artifact missing"
                exit 1
              fi
            displayName: Confirm release notes present
```

### Step 5 — End-to-end test

1. Open a real PR in `agency-gig-api` (e.g. "Add BookingRequest confirmation endpoint")
2. Link it to a work item: Story #12 "As a venue manager, I want to confirm booking requests"
3. Merge the PR
4. Verify `release-notes.md` artifact appears with correct content
5. Get TPL to review quality — confirm "What's New" is business-readable

### Step 6 — Team walkthrough

30-minute session:
- Show the pipeline Documentation stage in ADO
- Open a real generated `release-notes.md`
- Show how to update the prompt template in `mcp-doc-server/src/index.ts`

---

## Tools & Technologies

| Tool | Purpose |
|---|---|
| MCP SDK | Expose Claude call as a structured, reusable MCP tool |
| Claude API (`claude-sonnet-4-6`) | Generate release notes content |
| Azure DevOps Pipelines | Trigger on PR merge, gate on artifact |
| ADO REST API | Fetch PR title, description, linked work items |
| Azure Key Vault | Store `ANTHROPIC_API_KEY` and `ADO_PAT` |

---

## Proof of Knowledge

By completing this goal, the implementor demonstrates:
- MCP server construction using the MCP SDK (tool registration, schema, handler)
- Claude API integration within a CI/CD pipeline context
- Azure DevOps pipeline design: stages, artifact publishing, gate conditions
- Secure secrets management with Key Vault references in ADO

---

## Demo Scenario

> Merge PR "Add post-gig review endpoint" in `agency-gig-api`.
> Open the pipeline run in ADO → Documentation stage → `release-docs` artifact.
> Show `release-notes.md`:
>
> ```markdown
> ## What's New
> Bands and venues can now leave reviews after a completed gig, with a 1–5 star
> rating and optional comment. Reviews are visible on the other party's profile.
>
> ## Technical Changes
> - Added Review entity, EF Core migration, and REST endpoint POST /api/reviews
> - Review submission gated on booking status = Completed and gig date passed
> ```

---

## Risks & Mitigations

| Risk | Mitigation |
|---|---|
| API key in pipeline logs | Use ADO Key Vault variable groups; never echo the key |
| Generated notes poor quality first time | Iterate prompt template; TPL reviews first 5 outputs |
| Pipeline latency | Run Documentation stage in parallel with tests |
| MCP server cold start | Cache `node_modules`; pre-build in earlier pipeline step |
