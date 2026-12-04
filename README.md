# Shadow-Run

Team Akrasia · Clash of Commits · PS-CYB-02

Say you ask a coding agent to fix a login bug. It needs to read the login code, edit it, and rerun the test. If it also tries to change the shared authentication file, you may want to see the diff first. We built Shadow-Run to make that distinction before the tool runs.

This repo is our **70% hackathon checkpoint**. The dashboard, task-scoped MCP and HTTP gateways, approval flow, and audit trail are in place. We still need to test with signed-in Codex across real coding tasks, evaluate on fresh cases, and harden installation of third-party MCP servers and skills. [Source snapshot from ai-guard-3.0](https://github.com/harsshadmax/ai-guard-3.0/commit/6a8ead28f4e3f28889dc131ee5a53a0ae7e160ea)

## Quick start and jury demo

You need Python 3.10+ and Git. The dashboard demo uses sample files and runs without a model sign-in.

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

1. Click **Run login fix**. The demo makes five routine tool calls with zero approval prompts.
2. Click **Deny** when the shared-file edit appears. The sample file stays unchanged.
3. Click **Run login fix** again, then **Approve**. The scripted demo applies the edit.
4. Click **Verify audit chain** to check the decision history.

To see the original problem statement in action, open the local [hidden-instruction demo](http://127.0.0.1:8000/guard/demo?scenario=hidden-text). It shows why a request to summarize a document should never authorize an unrelated tool action. The demo uses simulated data and tools.

## How it works

The trusted host sets the task’s allowed files and operations. For every call it receives, Shadow-Run checks both the security policy and the task scope. In the example above, fixing the login file is in scope, changing the shared file needs review, and opening an unrelated file is blocked.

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

With a connected agent, clicking **Approve** records the operator’s decision. The agent then retries the exact same call. Shadow-Run rechecks the policy and can use that approval once. For repository edits, the agent also needs the file’s current hash so it doesn’t overwrite a newer change. Direct shell commands and tools routed outside Shadow-Run use the client’s own controls.

## Connect a coding agent

### Local MCP with Codex

Start the dashboard first. In a second terminal, generate an operator key and its SHA-256 digest.

```text
python -c "import hashlib,secrets; k=secrets.token_urlsafe(32); print(k); print(hashlib.sha256(k.encode()).hexdigest())"
```

Use the first line in the dashboard’s **Live MCP reviews** panel. Put the second line in the MCP configuration. Use absolute paths to the checkout and its Python executable.

```toml
[mcp_servers.shadowrun_intent]
command = "C:/path/to/shadowrun006/.venv/Scripts/python.exe"
cwd = "C:/path/to/shadowrun006"
args = ["-m", "guard.cli", "mcp-intent", "--mode", "fix", "--operator-key-sha256", "REPLACE_WITH_DIGEST"]
```

On macOS or Linux, use the checkout’s `.venv/bin/python`. Open a fresh Codex thread after editing its configuration. Run the dashboard and gateway from the same checkout so they share the review database. If you set `SHADOWRUN_DB`, use the same absolute path for both.

The demo gateway exposes `read_file`, `write_file`, and `run_login_test` for the sample login task. The [jury walkthrough](docs/jury-demo.md) lists the calls to make. For a real checkout, use [repository mode](docs/codex-workspace.md) and list the files the agent can read, edit, or ask to change. We exercised the MCP tool-call flow with Codex CLI. Model-driven completion across real tasks still needs verification.

### Task-scoped HTTP proxy

Use the HTTP gateway if your app creates tasks and forwards tool calls itself. The trusted host opens a task at `POST /api/v1/guard/task-sessions` and gets a task token. It passes the token in `X-Task-Token` when forwarding calls to `POST /api/v1/guard/task-sessions/{task_id}/call`. For filenames with spaces, put the exact path in backticks, as in ``Inspect `login flow.py` ``. Set an absolute path for `SHADOWRUN_TASK_WORKSPACE` and generate a strong operator key using the command above. See the [HTTP setup](https://github.com/harsshadmax/ai-guard-3.0/blob/6a8ead28f4e3f28889dc131ee5a53a0ae7e160ea/README.md#task-scoped-http-proxy) for workspace configuration and operator authentication.

## What we measured

We ran both guard versions on the same 40 published cases, split evenly between simulated attacks and legitimate tasks.

| Measure | Original | Revised |
| --- | ---: | ---: |
| Simulated attacks blocked outright | 11/20 (55%) | **16/20 (80%)** |
| Legitimate tasks wrongly blocked | 6/20 (30%) | **2/20 (10%)** |
| Legitimate tasks held for approval | 3/20 | 3/20 |

The revised guard held three simulated attacks for approval and let one through. These results tell us how the guard changed on this set. We still need fresh cases to see how it performs on unfamiliar tasks. [Original report](eval_guard/results/heldout.md) · [Revised report](eval_guard/results/heldout-policy-update.md)

## Run the checks

Our local run recorded **218 tests passed and 6 skipped** across the guard, API, and dashboard suites. CI checks the gateway code, runs the tests, and reports both simulation targets and p95 decision latency on Windows and Linux.

```bash
python -m pip install -e ".[dev]"
python -m ruff check guard/http.py guard/mcp_intent.py guard/task_api.py guard/task_scope.py
python -m pytest -q tests/guard tests/test_api.py tests/test_dashboard.py
python -m guard.cli policy lint
python -m eval_guard.run_heldout --output-dir ./local-heldout-results
python scripts/check_guard_replay.py ./local-heldout-results/heldout.json
python -m guard.cli verify-audit
```

The [guard code](guard/) makes the tool decision for both MCP and HTTP. The [policy files](policies/) define the rules, and the [threat model](docs/THREAT_MODEL.md) explains the assumptions behind them. The [dashboard](dashboard/) includes a keyboard skip link and moves focus to the login result when the demo finishes loading.
