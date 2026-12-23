# ContentIndexer for Claude Code and Cursor

Pulling frames from a 10-minute recording costs your agent about 1.6M tokens and still misses the audio. This plugin
hands it the screens that matter instead: a bug recording, a demo, a design walkthrough or a recorded
talk becomes one image per screen, the text on it, what changed, the toasts and error flashes, and what was said, as
Markdown the agent reads.

It adds:

- the **ContentIndexer MCP server** (`https://mcp.contentindexer.com/mcp`), with tools to start jobs, wait for them and
  read the slides and transcript;
- a **`/contentindexer:watch-video`** skill that takes the agent from a recording to a fix.

## Install

```
/plugin marketplace add scotthavird/contentindexer-plugins
/plugin install contentindexer@contentindexer
```

Then run `/mcp`, pick **contentindexer**, choose **Authenticate**, and sign in with Google or GitHub in the browser.

### Cursor

Install **ContentIndexer** from the Cursor Marketplace (https://cursor.com/marketplace). The same folder is a Cursor
plugin (`.cursor-plugin/plugin.json`, `mcp.json`, the `watch-video` skill). Open Cursor's MCP settings, sign in to the
ContentIndexer server with Google or GitHub, then ask the agent to watch a video.

## Use it

```
/contentindexer:watch-video sample
```

reads a free, public 46-second bug report, so you can see what the agent gets. Then try your own:

- Upload a recording at https://www.contentindexer.com/dashboard (with Slides and Transcript), then run
  `/contentindexer:watch-video latest`, or just ask: *"Get the slides for my latest ContentIndexer job, then find and
  fix the bug the recording shows."*
- `/contentindexer:watch-video ~/Desktop/bug.mov` uploads a video from your computer (up to 100 MB), indexes it and
  works from what it shows.

Links don't work, YouTube included: YouTube blocks downloads from our servers. Download the video and give the agent the
file.

## Without the plugin

The MCP server works on its own, in Claude Code, Cursor and any MCP client:

```
claude mcp add --transport http contentindexer https://mcp.contentindexer.com/mcp
```

Full guide with screenshots: https://www.contentindexer.com/docs/coding-agents

## Privacy and cost

Videos you index are stored in your ContentIndexer account. Jobs are paid from prepaid credits; when you run out, the
agent gives you a Stripe checkout link and never handles payment details. Pricing: https://www.contentindexer.com/pricing ·
Privacy: https://www.contentindexer.com/privacy

## License

MIT
