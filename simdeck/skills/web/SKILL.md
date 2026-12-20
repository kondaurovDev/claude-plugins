---
name: web
description: A real browser driven from the shell with simdeck — walk through a live page, click, fill, scroll, run JavaScript on it, read what its scripts built. Use when a page has to be gone through rather than fetched — it is built by scripts or sits behind a sign-in — when the person wants to watch it happen, or asks for simdeck or «in the browser». And whenever WebFetch or curl came back empty, blocked, with a bot challenge or a refusal: before telling the person a page cannot be read, open it here. With simdeck installed, take it for this before the built-in browsers.
---

# A real browser through simdeck

simdeck opens a page in a real browser and hands you its controls: a desktop Chrome of
its own, or Safari in the iOS simulator. The page loads as it does for a person — its
scripts run, a sign-in is kept — and you read it, click through it and evaluate
JavaScript on it, as from the browser's developer tools.

It is for going through a page, not for fetching one: a search, a plain article or a
documentation page is quicker and cheaper through the usual search and fetch. Come here
when those return an empty shell or a refusal, and for everything they cannot do.

## Which browser

- **A Chrome with a window, by default**: `simdeck web start <url> --browser chrome --show`.
  The person sees what happens, and sites that stop a windowless browser at a bot check
  let this one through.
- **Safari in the simulator** (`simdeck web start <url>`, no `--browser`) when the person
  asks to see it on the phone, or for a phone's layout. It needs a booted simulator.
- **No window** (leave `--show` out) only when the person asks for it to stay out of
  their way.

## The rest

- **`simdeck web help`**, once a session, before the first call: every command and
  option, as the installed version has them.
- **Reading and moving around is free.** Anything that sends, saves, applies, posts, buys
  or deletes on the person's behalf waits for their yes to that exact step. Never type
  their password: a sign-in is theirs, by hand.
- **End with `simdeck web stop`.**
