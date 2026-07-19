# Social Listening Agent

Use a real browser to find repeated questions, complaints, and customer language across social/community surfaces.

## Use this when

- The task needs dynamic or logged-in web pages.
- You need source URLs and excerpts, not just a model summary.
- The result should become an operational decision, report, or next action.

## Output standard

Every run should save source URLs, short excerpts, confidence, and structured rows before final analysis.

## Source Map

| Source | Best Use | Notes |
|---|---|---|
| BrowserMan | Logged-in pages, visual thread context, screenshots, and platforms without a structured source | Keep browser scope narrow and save URLs before analysis. |
| TweetClaw in OpenClaw | Structured X/Twitter search, tweet replies, user lookup, follower export, monitors, webhooks, and media links | Use public read collection first. Require approval for paid/private reads, exports, monitors, webhooks, and visible actions. Preserve IDs, URLs, cursors, and timestamps exactly. |
| BrowserMan + TweetClaw | X/Twitter work where both structured results and visual verification matter | Collect with TweetClaw, then open representative URLs with BrowserMan. |
| BrowserMan on community sites | Reddit, LinkedIn, YouTube, TikTok, Product Hunt, Xiaohongshu, Zhihu, and forums | Avoid sensitive/private conversations and record confidence per source. |

See the [OpenClaw + TweetClaw example](../../examples/openclaw-tweetclaw-social-listening.md)
for a copy-paste prompt and receipt fields.

See [`prompt.md`](prompt.md).
