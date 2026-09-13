# SavedThat plugin for Claude

Search the videos you saved from YouTube, YouTube Shorts, Instagram Reels and
TikTok by what was actually said in them, and pull the exact moment back out.

SavedThat (https://savedthat.app) transcribes every video you save and indexes
it for semantic search, so "the reel about proofing dough overnight" finds the
video and the timestamp, even when you cannot remember the title or who posted
it. Queries work across languages.

## What this plugin installs

| Component | What it is |
|---|---|
| `savedthat` MCP server | Remote HTTP server at `https://savedthat.app/api/mcp`. No account needed. Tools: `get_product_info`, `get_public_transcript`. |
| `savedthat-library` MCP server | Remote HTTP server at `https://savedthat.app/api/mcp/me`. Signs you in with your SavedThat account (OAuth 2.1) and searches your own saved videos. Tools: `search_my_library`, `get_moment`, `list_my_saves`, `get_my_transcript`. |
| `search-saved-videos` skill | Teaches Claude how to go from a half-remembered detail to the exact moment: search, let you pick the video, then pull a focused transcript window. |
| `SETUP.md` | Connects the servers, including the optional personal-library server. |

The library server asks you to sign in the first time Claude calls it. If you
skip the sign-in, the public server still works; `SETUP.md` walks through
connecting the library later.

## Permissions and data

Every tool is read-only. Nothing in this plugin can add, change or delete a
video, a transcript or an account.

- The public server reads SavedThat's public transcript index. It returns an
  excerpt of a transcript, never the whole third-party text, and never anything
  under a takedown.
- The personal server reads only the library of the account that signed in:
  saved video links, titles and their transcripts. It writes nothing.
- No conversation content is stored by either server.

Privacy policy: https://savedthat.app/privacy
Terms: https://savedthat.app/terms
Support: hello@savedthat.app

## Manual install

    /plugin marketplace add limerentt/savedthat-claude-plugin
    /plugin install savedthat

## Repository layout

    .claude-plugin/plugin.json     plugin manifest
    .mcp.json                      remote MCP server definition
    SETUP.md                       connection guide Claude follows after install
    skills/search-saved-videos/    how to find a moment in a saved library
    README.md                      this file

SavedThat is operated by Polev Digital FZ-LLC (RAKEZ, UAE). SavedThat is not
affiliated with YouTube, Instagram or TikTok.
