# ACP PR Reviewer: Agent-to-Agent Governance Demo

A three-agent pull-request reviewer that shows how [Agentic Control Plane](https://agenticcontrolplane.com) governs delegation between agents:

- **Scope narrows** at every hop (the scanner can't post, the test runner can't read secrets).
- **Budget propagates** and can only shrink (runaway bills stop at the first over-budget sub-call).
- **The human at the root is preserved.** Every audit log entry traces back to the person who opened the PR.

This is a demo of [A2A governance](https://agenticcontrolplane.com/agent-to-agent), not a real CI bot. A fuller, runnable Python version of the same pattern is written up in [Build a governed GitHub PR reviewer](https://agenticcontrolplane.com/blog/build-a-governed-github-pr-reviewer), part of the [Governed Agent Recipes series](https://agenticcontrolplane.com/series/governed-recipes). The two tools `secrets.scan` and `sast.run` are illustrative. Wire them to your actual scanner (Trufflehog, Semgrep, etc.) via a custom connector.

## The chain

```
Alice (human)
 └─ PR Reviewer            scopes: github.pr.read, github.pr.comment   | budget $5.00
     ├─ Security Scanner   scopes: github.pr.read (intersected)         | budget $1.00
     │                     tools: secrets.scan, sast.run
     │                     canDelegate: false
     │
     └─ Test Runner        scopes: github.pr.read (intersected)         | budget $0.50
                           tools: tests.run
                           canDelegate: false
```

These are example policy checks, not a list of tests that `run.sh` automatically executes. The events you see depend on the tools you connect and what the agents attempt:

| Attempted                                  | ACP response                                           |
|--------------------------------------------|--------------------------------------------------------|
| Scanner tries `github.pr.comment`          | Rejected with `-32004 Tool not permitted in delegation chain` |
| Test runner tries to spawn a sub-agent     | `agents.invoke` tool is not in its effective set       |
| Scanner runs past its $1.00 budget         | The scanner is stopped; the parent run continues       |
| PR description contains `169.254.169.254`  | A built-in platform rule blocks it at any depth |
| Reviewer tries to delegate to itself       | Rejected with a `CYCLE` error                           |

## Setup

**This modifies a workspace.** Use a test workspace and a pull request you control. [`setup.sh`](scripts/setup.sh) creates agent profiles; [`run.sh`](scripts/run.sh) starts a run. The reviewer profile includes permission to comment. Keep your API key out of the repository and chat.

From a terminal with Git, Bash, curl and Python 3:

```bash
git clone https://github.com/agentic-control-plane/acp-pr-reviewer-demo
cd acp-pr-reviewer-demo
```

```bash
# 1. Get a gsk_ API key from the ACP dashboard (API Keys page).
export ACP_API_KEY="gsk_yourslug_xxxxxxxxxxxx"

# 2. Create all three agents in your workspace.
./scripts/setup.sh

# The output prints the ids. Grab the PR Reviewer's id and export it:
export REVIEWER_PROFILE_ID="prof_…"

# 3. Replace this URL with your test PR.
./scripts/run.sh https://github.com/your-org/your-repo/pull/42
```

Open [Activity → Calls](https://cloud.agenticcontrolplane.com/activity) in your test workspace. Inspect a delegated call and compare its originating user, agent and permissions with the reviewer’s. The [delegation spec](https://github.com/agentic-control-plane/delegation-chain-spec) explains the chain fields.

## What to look for in the audit log

Each log row exported as NDJSON carries:

```json
{
  "timestamp": "2026-04-15T14:23:09.412Z",
  "tool": "sast.run",
  "ok": true,
  "identity": { "sub": "auth0|alice" },
  "agent": { "profileId": "security-scanner", "runId": "run_abc123" },
  "delegation": {
    "originSub": "auth0|alice",
    "depth": 2,
    "chain": ["pr-reviewer", "security-scanner"],
    "runChain": ["run_parent", "run_abc123"],
    "parentProfileId": "pr-reviewer"
  }
}
```

Drop that NDJSON into Splunk HEC, Datadog Logs, or Sumo. Now your security team can answer *who did what, through which agents, and was it authorized* from a single field on a single row.

## Next steps

- **Swap `secrets.scan` and `sast.run` for your real tools.** Register them as [custom connectors](https://agenticcontrolplane.com/docs) pointing at Trufflehog, Semgrep, SonarCloud, or your internal scanner.
- **Add a pre-hook** on the reviewer that routes high-severity findings to a human approver before the summary comment is posted.
- **Try other framework front-ends.** The same chain works from CrewAI, LangGraph, or the Anthropic Agent SDK, and delegations from each go through the same ACP checks.

---

Questions or issues: [agenticcontrolplane.com/community](https://agenticcontrolplane.com/community)

---

The delegation chain in the audit log follows [ADCS](https://github.com/agentic-control-plane/delegation-chain-spec), the open agent-delegation spec. To wire the same pattern into your own framework code, see [acp-governance-sdks](https://github.com/agentic-control-plane/acp-governance-sdks).
