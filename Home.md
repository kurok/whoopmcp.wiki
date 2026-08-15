# whoopmcp

A read-only [MCP](https://modelcontextprotocol.io) server for the
[WHOOP API v2](https://developer.whoop.com/api/): recovery, sleep, strain,
cycles and workouts, plus server-side trends, correlations and period
comparisons — from Claude Desktop, Claude Code, Cursor, or any other MCP
client.

![Terminal demo](https://raw.githubusercontent.com/kurok/whoopmcp/main/docs/demo.gif)

## Pages

- **[[Installation]]** — clone, install, register the WHOOP app, wire up an
  MCP client, verify with `whoopmcp doctor`.
- **[[Usage Patterns]]** — the four ways people actually run this: live
  local analysis, the persistent local store, hosted multi-member mode, and
  the operator command set.

## The short version

```bash
git clone https://github.com/kurok/whoopmcp && cd whoopmcp
python3.13 -m venv .venv && .venv/bin/pip install -e .
export WHOOP_CLIENT_ID=... WHOOP_CLIENT_SECRET=... WHOOP_REDIRECT_URI=https://...
.venv/bin/whoopmcp doctor     # three honest sentences about your setup
.venv/bin/whoopmcp login      # OAuth in the terminal, token stored locally
```

Then point your MCP client at `.venv/bin/whoopmcp` and ask it how your
recovery trended last month.

## Ground rules

- **Read-only against WHOOP.** No MCP tool can mutate your WHOOP account;
  the only mutating endpoint WHOOP exposes is reachable solely from the
  operator-run `whoopmcp delete-member` CLI, never from a model.
- **Local-first.** In default local mode nothing but your OAuth token
  touches disk. The persistent store is opt-in (`WHOOPMCP_CACHE=true`).
- **Not a medical device.** It reports numbers and the sample size behind
  them, never advice or diagnoses.

Reference docs in the repo: [SETUP](https://github.com/kurok/whoopmcp/blob/main/docs/SETUP.md)
(from-scratch walkthrough), [PRIVACY](https://github.com/kurok/whoopmcp/blob/main/PRIVACY.md),
[SECURITY](https://github.com/kurok/whoopmcp/blob/main/SECURITY.md),
[THREAT-MODEL](https://github.com/kurok/whoopmcp/blob/main/docs/THREAT-MODEL.md).
