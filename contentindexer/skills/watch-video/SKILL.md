---
name: watch-video
description: Watch a video for the user with ContentIndexer and work from what it shows. Use when the user points at a screen recording, bug video, Loom, demo, design walkthrough, product tour, slide talk or YouTube link and wants it understood, summarized, reproduced or turned into code changes, or says "watch this video", "what does the recording show", "fix the bug in the recording".
argument-hint: "[YouTube URL | job id | latest | sample]"
---

# Watch a video with ContentIndexer

You can't watch video, but the `contentindexer` MCP server can: it turns a video into one clean image per screen,
the text on each screen, what changed between screens, short-lived toasts and error flashes, and what was said over
each one, as Markdown (`slides.md`). Read that, then do the work the user asked for.

Argument: $ARGUMENTS

## 1. Find the job

- **A YouTube link** (`youtube.com/...` or `youtu.be/...`): call `submit_job` with `content_url` set to the link and
  `detectors: ["screen_slides", "transcription"]`. Pass `duration_seconds` if you know the length. It reserves the cost
  from the credit balance and returns a job id.
- **A job id**: use it.
- **`latest`, nothing, or "my recording"**: call `list_jobs` and take the newest job. If the user named a file, pick
  the job whose name matches.
- **`sample`**: job id `sample` is a public, already-indexed 46-second bug report. It is free and needs no upload, so
  use it to show the user how this works.
- **A local file or any other link** (`.mp4`, `.mov`, Loom, Drive): it can't be sent over MCP. Ask the user to upload
  it at https://www.contentindexer.com/dashboard (Upload a file, then New video, My uploads, with **Slides** and
  **Transcript** checked) and tell you when it's done. Then use `list_jobs`. Don't call `submit_job` with a
  non-YouTube link.

If a tool says you aren't signed in, tell the user to run `/mcp`, pick **contentindexer** and choose **Authenticate**.

## 2. Wait for it

Call `check_job_status` until the state is `SUCCEEDED` or `FAILED`. A short recording takes a minute or two. Between
checks, tell the user it is still processing; don't poll in a tight loop.

- `FAILED`: tell the user what the status says. Don't retry on your own; a retry costs credits.
- A credit error from `submit_job`: call `list_credit_packages`, then `create_checkout`, and give the user the
  `checkout_url`. They pay on Stripe; you never handle payment details. Confirm with `get_credits`, then submit again.

## 3. Read it

Call `get_slides_markdown` with the job id. Each section is one screen in time order with:

- its time range and an image URL (valid for 1 hour),
- **what changed** from the screen before (where, and which text appeared or went away),
- the **text on screen** (OCR),
- **Transient**: toasts, popups and error flashes that came and went, with what they said,
- **what was said** while it was on screen.

When the job also ran `cursor_tracking`, a **Timeline** at the top lists every screen change, transient and inferred
click, typing or scroll in order. The actions are guesses from cursor movement, so confirm them against the screens.
For a long recording, pass `max_screens` (say 8–15) to save tokens: only that many screens keep their image and
screen text, and the rest keep their times, changes and transcript.

If the job ran without `screen_slides` (status `not_requested`), say so, and for a YouTube link offer to submit it
again with `["screen_slides", "transcription"]`. For per-screen JSON (image URLs, change regions, events with
timestamps) use `get_job_slides`. When the text isn't enough, open a screen's image URL.

## 4. Do the work

Ground everything in what the video shows, and cite screens by time (`0:12–0:19`) so the user can check.

- **Bug recording**: name the steps the person took, the expected vs. actual result, and the exact error text (look in
  Transient and what changed). Then find the code behind those screens in this repo (search for the on-screen labels
  and messages) and fix it. Say which screen proves the bug and how your change fixes it.
- **Demo or design walkthrough**: list every change it asks for, with the screen each comes from, before you edit.
- **Talk or tutorial**: summarize it, or turn it into the steps or code it teaches.

If the video doesn't show something you need, say so instead of guessing.
