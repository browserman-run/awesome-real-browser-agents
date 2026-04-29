# OpenClaw Integration

[OpenClaw](https://openclaw.ai) is a useful runtime for persistent AI operators: agents with memory, files, tools, and scheduled routines.

A common setup:

1. Deploy OpenClaw yourself or use [ClawMama](https://clawmama.run) for hosted setup.
2. Install/connect BrowserMan.
3. Add BrowserMan skill/tool instructions to the OpenClaw workspace.
4. Save workflows from this repo as prompts or skills.
5. Run the agent on a schedule or on demand.

Useful daily heartbeat pattern:

```text
Every day at 8:00 AM, run the Daily Brand Radar workflow.
Read yesterday's report and the source watchlist first.
Do not repeat old items unless there is a new development.
Include source URLs for every claim.
If nothing changed, say "No material change".
```
