# ContentIndexer for Claude Code and Cursor

Pulling frames from a 10-minute recording costs your agent about 1.6M tokens and still misses the audio. This plugin
hands it the screens that matter instead: a bug recording, a demo, a design walkthrough or a recorded
talk becomes one image per screen, the text on it, what changed, the toasts and error flashes, and what was said, as
Markdown the agent reads.

It adds:

- the **ContentIndexer MCP server** (`https://mcp.contentindexer.com/mcp`), with tools to start jobs, wait for them and
  read the slides and transcript;
- a **`/contentindexer:watch-video`** skill that takes the agent from a recording to a fix.

## Set up

After installing the plugin, open your agent's MCP server list, pick **contentindexer**, and sign in with Google or
GitHub in the browser. Guide with screenshots for Claude Code, Cursor and other agents:
https://www.contentindexer.com/docs/coding-agents

## Use it

Ask `/contentindexer:watch-video` for `sample`: it reads a free, public 46-second bug report, so you can see what the agent gets. Then try your own:

- Upload a recording at https://www.contentindexer.com/dashboard (with Slides and Transcript), then ask
  `/contentindexer:watch-video` for `latest`, or just say: *"Get the slides for my latest ContentIndexer job, then find and
  fix the bug the recording shows."*
- Give it a video file on your computer (up to 100 MB): it uploads and indexes the file, then works from what it shows.

Links don't work, YouTube included: YouTube blocks downloads from our servers. Give the agent the video
file instead.

## Privacy and cost

Videos you index are stored in your ContentIndexer account. Jobs are paid from prepaid credits; when you run out, the
agent gives you a Stripe checkout link and never handles payment details. Pricing: https://www.contentindexer.com/pricing ·
Privacy: https://www.contentindexer.com/privacy

## License

MIT
