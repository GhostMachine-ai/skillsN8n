---
name: n8n-remote-control
description: Use when the user wants to iterate on an n8n workflow from a phone or browser, continue an n8n session remotely, monitor a long `test_workflow` or `execute_workflow` run away from the keyboard, get push notifications when an n8n workflow finishes or fails, or asks about pairing Claude Code Remote Control with n8n MCP. Triggers on "remote control n8n", "from my phone", "monitor this workflow remotely", "push me when the workflow finishes", "run n8n from mobile", "away from my laptop", "long test run".
---

# n8n Remote Control

Claude Code Remote Control bridges an already-running local `claude` process to a browser or mobile client on claude.ai. For n8n work specifically, that means iterating on a workflow while walking around: kick off `test_workflow` at the desk, keep prompting from the phone, get pushed when the run finishes.

The feature itself is documented in the agentskills skill `claude-code-remote-control`. This skill covers only what changes when the workflow you're driving is n8n.

## Non-negotiables

1. **Start Remote Control before you walk away.** A running `claude` process can be bridged; a closed terminal cannot. `claude remote-control` (server mode) is the only way to *start* work from the phone; the other two modes need you at the machine to start.
2. **MCP still runs on the local machine.** The n8n MCP server the local `claude` connected to at startup keeps serving requests, but only through *that* local process. There is no remote MCP path: the phone drives the local `claude`, the local `claude` drives the MCP, the MCP drives n8n.
3. **The n8n instance is independent of `claude`.** If `claude` dies mid-`test_workflow`, the workflow itself keeps running in n8n. You just lose the chat about it. Reconnect by starting a fresh `claude` session and `get_execution` on the id you had.

## When Remote Control fits n8n iteration

| Scenario | Fits? | Why |
|---|---|---|
| Long `test_workflow` on a webhook-triggered chain (multi-minute LLM + downstream calls) | Yes | You can kick off the run and keep prompting from the phone about what to try next |
| Waiting on a scheduled trigger to fire | Yes | Push notification surfaces the execution the moment `claude` reports back |
| `execute_workflow` on a production job you want to babysit | Yes | Same as above; you get notified on completion or failure |
| Building a workflow from scratch | No | Design work is easier with the desktop UI open next to `claude`; Remote Control adds latency without value |
| Debugging a subtle expression / connections bug | No | You will want to open the n8n UI to inspect wires; the phone client shows only the CLI, not the n8n canvas |

## Push notifications, applied to n8n

Push fires on turn boundaries in `claude`, not on n8n events. Two consequences:

1. **You are notified when `claude` finishes talking, not when the workflow finishes running.** If you told `claude` to "run `test_workflow` and wait for the result," push arrives when `claude` has the result to report, which is close to the workflow finishing.
2. **A workflow that finishes while `claude` is idle produces no push.** You'll only see it next time you check in and prompt "any news?", or by opening the n8n UI. Fix: tell `claude` explicitly to poll (`get_execution` in a loop with a delay) so the notification fires when it has an answer.

## Anti-patterns

| Anti-pattern | What actually happens | Fix |
|---|---|---|
| Closing the terminal after `/remote-control` and expecting the session to survive | Session ends the moment the process exits | Use `claude remote-control` (server mode), or leave the process running in tmux/screen/nohup |
| Expecting the mobile client to show the n8n canvas | It shows the `claude` CLI, not n8n | Keep the n8n UI on a tab you can open separately |
| Prompting `claude` with "run this test and text me" and walking away, no explicit poll | `claude` runs the test, gets no immediate result, sits idle, no push | Ask for an explicit poll: "run `test_workflow`, then `get_execution` every 30s until it completes, then summarize" |
| Assuming `test_workflow` side effects are safe because you're remote | Same side effects as running it locally: Slack sends, DB writes, HTTP POSTs all fire for real | Pin the risky nodes first, or use a staging credential set, same rules as running at the desk |
| Running Remote Control simultaneously with Ultraplan or another loop-taker | They conflict, Remote Control disconnects | Pick one for the session |

## Reference files

For the feature itself (setup, three start modes, troubleshooting error strings), invoke the agentskills skill `claude-code-remote-control` via the Skill tool. Don't restate that content here.
