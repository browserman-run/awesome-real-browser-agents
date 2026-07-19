# OpenClaw Integration

[OpenClaw](https://openclaw.ai) is a useful runtime for persistent AI operators: agents with memory, files, tools, and scheduled routines.

A common setup:

1. Deploy OpenClaw yourself or use [ClawMama](https://clawmama.run) for hosted setup.
2. Install/connect BrowserMan.
3. Add BrowserMan skill/tool instructions to the OpenClaw workspace.
4. Save workflows from this repo as prompts or skills.
5. Run the agent on a schedule or on demand.

## Optional Structured X/Twitter Source

For social listening, keep BrowserMan as the browser evidence path for logged-in
pages, visual inspection, screenshots, and any page where layout or context
matters. If the OpenClaw workspace also has
[TweetClaw](https://github.com/Xquik-dev/tweetclaw) installed, use it as a
structured X/Twitter source when the run needs stable tweet IDs, reply search,
user lookup, follower export, media links, monitors, webhooks, or giveaway draw
inputs.

Install the plugin in the OpenClaw workspace:

```bash
openclaw plugins install clawhub:@xquik/tweetclaw
openclaw gateway restart
openclaw config set plugins.entries.tweetclaw.config.apiKey "$XQUIK_API_KEY"
openclaw config set tools.alsoAllow '["explore", "tweetclaw"]'
```

Use TweetClaw for read-only collection first:

1. Run `explore` to choose the X/Twitter endpoint for search, replies, or user
   lookup.
2. Call `tweetclaw` with the selected path, method, query, and body.
3. Save returned tweet IDs, user IDs, URLs, cursors, timestamps, and fetch notes
   in the workflow receipt.
4. Open representative URLs with BrowserMan when visual context, screenshots,
   or logged-in verification matters.
5. Require explicit approval before any follower export, post, reply, like,
   retweet, follow, DM, media upload, webhook change, monitor change, paid or
   private read, or profile update.

Xquik is an independent third-party service. Not affiliated with X Corp. "Twitter" and "X" are trademarks of X Corp.

Useful daily heartbeat pattern:

```text
Every day at 8:00 AM, run the Daily Brand Radar workflow.
Read yesterday's report and the source watchlist first.
Do not repeat old items unless there is a new development.
Include source URLs for every claim.
If nothing changed, say "No material change".
```
