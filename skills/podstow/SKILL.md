---
name: podstow
description: Send a web article, or text you wrote (a summary, research report or digest), to the user's private podstow podcast feed, where it is narrated with text to speech so they can listen later. Use when the user asks to listen to something, send it to podstow or their feed, or asks what is in their feed or how to listen.
---

# podstow

podstow turns articles and AI-written text into podcast episodes on the user's private RSS feed. It reads the text word for word in one voice. It does not rewrite it into a show.

The tools come from the podstow MCP server at `https://mcp.podstow.app/`. The user signs in with OAuth the first time a tool is called. Each tool's input schema comes from the server; this skill says when to call which.

## Publishing

- `submit_url`: the user wants to listen to a web page. Pass a complete `https://` URL to a publicly readable article. Uses one article from the user's quota.
- `submit_text`: the user wants to listen to text you wrote, such as a summary, a research report or a digest. Send plain text, not Markdown, with a short title; the feed shows it as `[AI] <title>`. Set `lang` (`en`, `de`, `fr` and so on) when you know the language. Uses one article from the user's quota.

Both return whether the user is set up to listen, and a call over the quota is refused with `quota_exceeded`, so don't call `get_account` before submitting.

## Reading back

- `list_episodes`: the user asks what is in their feed, or names an episode. Don't call it unprompted.
- `get_episode_transcript`: the user wants the text of an episode. Pass the `transcriptHandle` from a `list_episodes` item.
- `get_account`: the user asks about their plan, quota, usage, voice or whether their podcast app is connected.

Read calls do not use the quota.

## Listening

- `show_listen_instructions`: a submit or `get_account` response has `setUpToListen: false` and you are talking with the user, or the user asks how to listen or where their feed is. It is the only tool that returns the feed URL. The URL works like a password for the whole feed, so give it only to the user who asked. Don't offer it again once `setUpToListen` is `true` unless the user asks.

## Errors

A tool that refuses a call returns a result with `isError: true` whose text is a JSON object with `class`, `code` and `message`. A request refused before the tool runs (sign-in, scope, rate limit) is a JSON-RPC error carrying the same object as its `data`. Retry only when `class` is `retriable`: up to three attempts, backing off from 500 ms, waiting no longer than `retryAfterMs` when it is given. Tell the user about a `fatal` error without retrying. On `quota_exceeded`, tell the user when the limit lifts (`resetsAt`, when present) and how to lift it sooner (`unblock`, at `upgradeUrl`).
