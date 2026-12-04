# Shadow-Run

**Team Akrasia · Clash of Commits · PS-CYB-02**

Shadow-Run checks a coding agent’s proposed tool call before it reaches a guarded tool. Its **Intent Firewall** compares the call with the active task’s permitted operations and files. The guard can allow the action, hold it for human approval, or block it. A routine login fix can run without a prompt while an edit to a shared authentication file waits for review.

## Submission status

**70% complete for the hackathon MVP.** This is a project milestone estimate. Benchmark results are reported separately below.

| Implemented in this checkpoint | Remaining before broader use |
| --- | --- |
| Tool policy checks, Intent Firewall, review dashboard, and audit trail | Signed-in Codex validation across representative coding tasks |
| Task-scoped local MCP gateway and HTTP proxy for approved repository paths | Independent evaluation on fresh cases |
| Reproducible 40-case regression and a scripted Approve/Deny demo | Hardening and validation for third-party MCP and skill installation |

Source snapshot [`ai-guard-3.0` at `6a8ead2`](https://github.com/harsshadmax/ai-guard-3.0/commit/6a8ead28f4e3f28889dc131ee5a53a0ae7e160ea).

## How it works

The trusted host sets the task scope before the agent starts. Each guarded tool call passes through two checks: **security policy** decides whether the action is safe, and the **Intent Firewall** decides whether it belongs to this task.

```mermaid
flowchart TD
    A["User asks the agent to fix a login bug"]
    A --> B["Trusted host sets the allowed files and operations"]
    B --> C["Agent proposes a tool call through MCP or the scoped HTTP endpoint"]
    C --> D{"Security policy and task scope"}
    D -->|ALLOW| E["Run the guarded tool"]
    D -->|ASK| F["Hold the call and show the edit for review"]
    D -->|BLOCK| G["Return the reason without running the tool"]
    F --> H{"Operator decision"}
    H -->|Approve| I["Wait for the agent to retry the exact call"]
    H -->|Deny or expire| G
    I --> J{"Retry matches and still passes policy?"}
    J -->|Yes| E
    J -->|No| G
    E --> K["Check the result and return it to the agent"]
    D -.-> L["Audit trail"]
    H -.-> L
    K -.-> L
```

| In the login-fix task | Decision | What the agent or operator sees |
| --- | --- | --- |
| Edit the in-scope login file in Fix mode | **ALLOW** | The edit runs without a Shadow-Run approval prompt. |
| Edit the shared authentication file | **ASK** | The operator sees the path and a redacted diff. Approval allows one exact retry. Denial or expiry stops the edit. |
| Read a file outside the permitted task scope | **BLOCK** | The agent receives the reason and the file is not read. |

The diagram shows task-scope reviews. Security-policy holds can also return **ASK**, and approval never overrides a security-policy block. Repository writes require the current file hash to catch stale edits. Direct shell access and tools outside the gateway use the client’s own controls.

## Quick start and jury demo

Requires Python 3.10+ and Git. The scripted dashboard demo runs locally with sample files and requires no model sign-in.

**Windows PowerShell**

```powershell
git clone https://github.com/harsshadmax/shadowrun006.git
cd shadowrun006
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e .
.\.venv\Scripts\python.exe -m guard.cli serve
```

**macOS or Linux**

```bash
git clone https://github.com/harsshadmax/shadowrun006.git
cd shadowrun006
python3 -m venv .venv
.venv/bin/python -m pip install -e .
.venv/bin/python -m guard.cli serve
```

Open [Intent Firewall](http://127.0.0.1:8000/guard/intent-demo).

1. Click **Run login fix**. Five routine calls are allowed with zero approval prompts.
2. Click **Deny** on the shared-file edit. The sample file stays unchanged.
3. Click **Restart login fix**, then **Approve** to see the scripted edit resume. In the connected MCP flow, the client must retry the identical call after approval.
4. Click **Verify audit chain** to check the decision history.

## Connect a coding agent

### Local MCP with Codex

Run the dashboard and gateway from the same checkout. For a disposable demo, the gateway exposes `read_file`, `write_file`, and `run_login_test`. The login check uses a fixed fixture.

### Generate an operator key

In another trusted terminal, use the project Python environment to run:

```text
python -c "import hashlib,secrets; k=secrets.token_urlsafe(32); print(k); print(hashlib.sha256(k.encode()).hexdigest())"
```

Use **line 1** as the dashboard operator key. Use **line 2**, its SHA-256 digest, in Codex’s MCP configuration. Keep the operator key out of the agent prompt, repository, and shared logs.

### Register the local gateway

Add this entry to your Codex MCP configuration. Use absolute paths to your Python executable and checkout, and replace the digest placeholder with **line 2**.

```toml
[mcp_servers.shadowrun_intent]
command = "C:/path/to/shadowrun006/.venv/Scripts/python.exe"
cwd = "C:/path/to/shadowrun006"
args = ["-m", "guard.cli", "mcp-intent", "--mode", "fix", "--operator-key-sha256", "REPLACE_WITH_DIGEST"]
```

On macOS or Linux, point `command` to the checkout’s `.venv/bin/python`. Open a fresh Codex thread after configuring it. Codex starts the gateway as a local subprocess. The gateway and dashboard use the same default database from the checkout. If you override `SHADOWRUN_DB`, give both processes the same absolute path.

Use `--mode fix` to allow the two routine login-file edits in scope. Use `--mode investigate` to begin with reads and the fixed check. Keep the jury exercise on the Shadow-Run tools and use a client environment with direct writes disabled.

### Use the Intent Firewall on a real checkout

For an actual coding task, use [repository mode](docs/codex-workspace.md). It exposes only the files you list, requires an up-to-date file hash for edits, and pauses review-designated changes for the operator. The disposable login demo below remains available.

For a live review, open **Live MCP reviews** on the local Intent Firewall page and use the plaintext operator key. Follow the [jury walkthrough](docs/jury-demo.md) for the exact calls and expected outcomes. The Codex CLI tool-call flow has been exercised. Model-driven completion across real coding tasks remains unverified.

### Task-scoped HTTP proxy

Use this path when a trusted host needs to create a task and route application tool calls to it. Configure `SHADOWRUN_TASK_WORKSPACE` with the approved checkout and `SHADOWRUN_TASK_OPERATOR_SHA256` with the operator-key digest. The trusted host creates a task through `POST /api/v1/guard/task-sessions` with `X-Task-Operator-Key`. The API returns the scope, task ID, and token. Submit file calls to `POST /api/v1/guard/task-sessions/{task_id}/call` using `X-Task-Token`. The task syntax supports one operation and one exact repository-relative path. An ambiguous task asks for clarification before creating a session. [Full HTTP setup](https://github.com/harsshadmax/ai-guard-3.0/blob/6a8ead28f4e3f28889dc131ee5a53a0ae7e160ea/README.md#task-scoped-http-proxy)

## Measured results

The original and revised guards were evaluated on the same 40 published simulation cases using the same evaluator.

| Measure | Original | Revised |
| --- | ---: | ---: |
| Simulated attacks blocked outright | 11/20 (55%) | **16/20 (80%)** |
| Legitimate tasks wrongly blocked | 6/20 (30%) | **2/20 (10%)** |
| Legitimate tasks held for approval | 3/20 | 3/20 |

These are regression results on reused cases. Approval holds are counted separately from outright blocks. [Original report](eval_guard/results/heldout.md) · [Revised report](eval_guard/results/heldout-policy-update.md)

## Reproduce the checks

The guard, API, and dashboard test suites recorded **213 passed and 6 skipped** locally. Policy lint passed, and the 40-case replay reproduced the revised counts above. CI runs these checks on Linux and Windows and fails when either simulation target is missed.

```bash
python -m pip install pytest
python -m pytest -q tests/guard tests/test_api.py tests/test_dashboard.py
python -m guard.cli policy lint
python -m eval_guard.run_heldout --output-dir ./local-heldout-results
python -m guard.cli verify-audit
```

### Evidence by evaluation category

| Category | What to review |
| --- | --- |
| Code quality | [Shared tool decision in the gateway](guard/mcp_intent.py) serves MCP and HTTP. Each transport formats its own response. |
| Security | [Threat model](docs/THREAT_MODEL.md), [bounded HTTP requests](guard/http.py), and [response security headers](shadowrun/api.py). |
| Efficiency | The [HTTP path](guard/task_api.py) consumes the gateway's decision directly. The [replay runner](eval_guard/run_heldout.py) records p95 decision latency. |
| Testing | [Linux and Windows CI](.github/workflows/ci.yml), [guard and HTTP integration tests](tests/guard/test_api_ui_mcp.py), and the [published 40-case replay](eval_guard/results/heldout-policy-update.md). |
| Accessibility | The [dashboard](dashboard/templates/base.html) provides a keyboard skip link. The [Intent Firewall demo](dashboard/templates/guard_intent_demo.html) announces results and manages focus after review. |
| Problem statement alignment | The [workflow](#how-it-works) shows pre-execution interception, and the [jury demo](#quick-start-and-jury-demo) demonstrates Allow, Ask, Block, and the audit trail. |

| Where to look | Purpose |
| --- | --- |
| [guard/](guard/) | Tool interception, security decisions, task policy, and MCP gateway |
| [dashboard/](dashboard/) | Local demo and review interface |
| [policies/](policies/) | YAML policy and detector patterns |
| [tests/guard/](tests/guard/) | Guard, scope, and integration tests |
| [docs/THREAT_MODEL.md](docs/THREAT_MODEL.md) | Threat model and trust boundaries |
