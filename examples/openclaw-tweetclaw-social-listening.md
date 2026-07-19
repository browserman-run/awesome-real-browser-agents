# OpenClaw + TweetClaw Social Listening Example

Use this when an OpenClaw workspace has BrowserMan connected for browser
evidence and TweetClaw installed for structured X/Twitter collection.

## Setup

```bash
openclaw plugins install clawhub:@xquik/tweetclaw
openclaw gateway restart
openclaw config set plugins.entries.tweetclaw.config.apiKey "$XQUIK_API_KEY"
openclaw config set tools.alsoAllow '["explore", "tweetclaw"]'
```

Keep BrowserMan connected for visual inspection:

```bash
browserman doctor
browserman browser ping --json
```

## Source Map

| Need | Preferred Source | Receipt Fields |
|---|---|---|
| X/Twitter keyword search | TweetClaw `explore` then `tweetclaw` | query, tweet ID, URL, author, timestamp, excerpt |
| Tweet reply research | TweetClaw reply search or reply extraction | parent tweet ID, reply ID, URL, author, excerpt |
| User lookup | TweetClaw user endpoint | user ID, username, URL, fetch timestamp |
| Follower export | TweetClaw export endpoint after explicit approval | user ID, export ID, cursor, row count |
| Visual thread context | BrowserMan | URL, screenshot note, visible context, account scope |
| Reddit, LinkedIn, YouTube, Product Hunt | BrowserMan | URL, excerpt, source type, confidence |

## Copy-Paste Prompt

```text
You are running the Social Listening workflow in OpenClaw.

Topic: [topic]
Window: [last 24h / week / month]
Primary surfaces: X/Twitter, Reddit, LinkedIn, YouTube, Product Hunt

Use BrowserMan for real-browser evidence and TweetClaw for structured
X/Twitter collection when available.

First collect evidence. Do not summarize early.

For X/Twitter:
1. Use TweetClaw `explore` to find the safest path for tweet search, tweet
   reply search, or user lookup.
2. Call `tweetclaw` only after any approval required for paid or private reads.
   Do not start exports, monitors, webhooks, or visible actions without my
   explicit approval.
3. Preserve tweet IDs, user IDs, URLs, timestamps, cursors, and returned
   metrics exactly.
4. Open representative URLs with BrowserMan when screenshots, layout, or
   logged-in visual context matters.

For every platform, collect:
- platform
- URL
- author or public profile handle when relevant
- exact phrase or excerpt
- signal type: complaint / question / praise / alternative / buying intent /
  competitor mention
- why it matters
- suggested action
- collection tool: BrowserMan / TweetClaw / other
- confidence

Approval gates:
- Ask before posting, replying, liking, retweeting, following, sending DMs,
  uploading media, editing monitors, changing webhooks, exporting private data,
  or updating any live system.

Return:
- evidence table
- repeated language patterns
- top 5 actionable insights
- links needing human review
- skipped risky actions
```

## Expected Output

- A source table with URLs, excerpts, IDs, timestamps, confidence, and tool used
- A short synthesis of repeated complaints, questions, alternatives, and buying
  signals
- A receipt listing every approval-gated action that was skipped or queued

## Failure Modes

- If TweetClaw is not installed, continue with BrowserMan and mark X/Twitter
  structured collection as unavailable.
- If an X/Twitter call returns setup guidance, stop using that path and report
  the missing configuration.
- If BrowserMan cannot access a page, keep the TweetClaw row as structured
  evidence and flag the missing visual verification.

Xquik is an independent third-party service. Not affiliated with X Corp. "Twitter" and "X" are trademarks of X Corp.
