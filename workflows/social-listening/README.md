# Social Listening Agent

Use a real browser to find repeated questions, complaints, and customer language across social/community surfaces.

## Use this when

- The task needs dynamic or logged-in web pages.
- You need source URLs and excerpts, not just a model summary.
- The result should become an operational decision, report, or next action.

## Output standard

Every run should save source URLs, short excerpts, confidence, and structured rows before final analysis.

## X/Twitter source routing

When X/Twitter is in scope, use BrowserMan for dynamic pages, logged-in views,
and source verification. If the operator also has an agent-native X/Twitter
tool such as [Hermes Tweet](https://github.com/Xquik-dev/hermes-tweet), use it
first for structured public reads, then open BrowserMan only for pages that need
browser context or visual confirmation.

See [`prompt.md`](prompt.md).
