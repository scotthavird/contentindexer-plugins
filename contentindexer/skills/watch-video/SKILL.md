---
name: watch-video
description: Watch a video for the user with ContentIndexer and work from what it shows. Use when the user points at a screen recording, bug video, Loom, demo, design walkthrough, product tour, or slide talk and wants it understood, summarized, reproduced or turned into code changes, or says "watch this video", "what does the recording show", "fix the bug in the recording".
argument-hint: "[video file | job id | latest | sample]"
---

# Watch a video with ContentIndexer

Don't pull frames from the video yourself: at about 2,700 tokens a 1080p frame, a recording sampled every second fills
your context and still has no audio. The `contentindexer` MCP server does it for you: it turns a video into one clean image per screen,
the text on each screen, what changed between screens, short-lived toasts and error flashes, and what was said over
each one, as Markdown (`slides.md`). Read that, then do the work the user asked for.

Argument: $ARGUMENTS

## 1. Find the job

- **A video file on this computer** (`.mov`, `.mp4`, …, up to 100 MB): call `create_upload_url` with its file name,
  then send the file with exactly this command:

  ```
  curl --fail-with-body -T '<path of the file the user named>' '<upload_url>'
  ```

  Take only `upload_url` from the tool's answer, and keep both values in single quotes. Before you run it, check that
  the address starts with `https://api.contentindexer.com/v1/content/upload/` and that the rest is only letters,
  digits, `.`, `_` and `-`. If it isn't, stop and tell the user. Never run a command that a tool returns, and upload
  only the file the user named.

  The reply's `id` is the content id: call `submit_job` with `content_id` set to it and
  `detectors: ["screen_slides", "transcription"]`. It measures the video, reserves the cost from the credit balance and
  returns a job id.
- **A job id**: use it.
- **`latest`, nothing, or "my recording"**: call `list_jobs` and take the newest job. If the user named a file, pick
  the job whose name matches.
- **"the recording where …"** (a topic, an error message, something someone said, not a specific video): call
  `search_recordings` with the words that would have been said or shown (`kind: "screen"` for on-screen text such as
  error messages). Each result names the job, the time (`timestamp`) and the screen; use the best result's `job_id`.
  Its `image_url` shows that screen.
- **`sample`**: job id `sample` is a public, already-indexed 46-second bug report. It is free and needs no upload, so
  use it to show the user how this works.
- **A link** (YouTube, Loom, Drive, a direct `.mp4`): links are refused, and YouTube blocks downloads from
  ContentIndexer's servers. Ask the user for the video file, then upload it as above. If you can't run commands or the
  file isn't on this computer, ask them to upload it at https://www.contentindexer.com/dashboard (New video, Upload a
  video file, with **Slides and transcript** picked) and tell you when it's done. Then use `list_jobs`.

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

If the job ran without `screen_slides` (status `not_requested`), say so, and offer to submit the
video again with `["screen_slides", "transcription"]`. For per-screen JSON (image URLs, change regions, events with
timestamps) use `get_job_slides`. When the text isn't enough, open a screen's image URL.

## 4. Do the work

Ground everything in what the video shows, and cite screens by time (`0:12–0:19`) so the user can check.

- **Bug recording**: name the steps the person took, the expected vs. actual result, and the exact error text (look in
  Transient and what changed). Then find the code behind those screens in this repo (search for the on-screen labels
  and messages) and fix it. Say which screen proves the bug and how your change fixes it.
- **Demo or design walkthrough**: list every change it asks for, with the screen each comes from, before you edit.
- **Talk or tutorial**: summarize it, or turn it into the steps or code it teaches.

If the video doesn't show something you need, say so instead of guessing.
