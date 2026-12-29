# SavedThat plugin for Claude

Search the videos you saved from YouTube, YouTube Shorts, Instagram Reels and
TikTok by what was actually said in them, and pull the exact moment back out.

SavedThat (https://savedthat.app) is a personal library: you save a video, it is
transcribed for you, and you can later find "the reel about proofing dough
overnight" by meaning, even when you cannot remember the title or who posted it.
Queries work across languages.

## What this plugin installs

| Component | What it is |
|---|---|
| `savedthat` MCP server | Remote HTTP server at `https://savedthat.app/api/mcp`. No account needed. Tools: `get_product_info`, `get_public_transcript`. |
| `savedthat-library` MCP server | Remote HTTP server at `https://savedthat.app/api/mcp/me`. Signs you in with your SavedThat account (OAuth 2.1) and works with your own library. |
| `search-saved-videos` skill | Teaches Claude how to go from a half-remembered detail to the exact moment: search, let you pick the video, then read a focused transcript window. |
| `SETUP.md` | Connects the servers, including the optional personal-library server. |

### Tools of the personal-library server

| Tool | What it returns or does | Writes? |
|---|---|---|
| `search_my_library` | Videos from your own library that match a topic, each with one matching quote, a timestamp and a link | No |
| `get_moment` | A transcript window around one moment of a video you saved (about 2 minutes by default) | No |
| `list_my_saves` | Your saved videos, newest first | No |
| `get_my_transcript` | The transcript of one video you saved | No |
| `get_my_queue` | Videos you sent from the SavedThat app with "Send to" | No |
| `mark_queue_done` | Closes one entry of that queue | Yes, your queue only |
| `save_videos` | Adds video links you give it to your own library | Yes, your library only |
| `show_creators` | The list of creator libraries | No |
| `search_creator_videos` | Short quotes from a creator's videos, each with a timestamp and a link to the original | No |
| `get_creator_moment` | About 90 seconds of transcript around one moment of a creator's video, with a link to that second | No |
| `show_plans` | SavedThat's plan and a link to subscribe; charges nothing itself | No |

The library server asks you to sign in the first time Claude calls it. If you
skip the sign-in, the public server still works; `SETUP.md` walks through
connecting the library later.

## Content and rights

No tool in this plugin searches or browses YouTube, Instagram or TikTok.

- **Your library holds what you chose.** You add links (from the share sheet,
  the web or `save_videos`) or import the saves of your own account, and
  SavedThat prepares a transcript so you can find a moment again.
- **Creator libraries are chosen by us.** They are public YouTube videos of
  selected channels, transcribed by SavedThat from their captions. They are
  kept apart from your library and returned only as short excerpts with a link
  to the original. They are not offered in ChatGPT.
- **Only you can see what you saved.** The library tools read only the library
  of the account that signed in. The videos themselves are public: a
  transcript can also be on a public savedthat.app page, all of it for a short
  video, the opening part for a longer one, and signed-in users can read the
  whole text there. Those pages never say who saved a video.
- **Rights stay with the creators.** SavedThat grants no license to anyone's
  videos or words. Every result points back to the original video on its own
  platform, at the second it comes from.
- **Third-party text outside your library is returned only as excerpts.**
  `get_public_transcript` returns the opening excerpt of a transcript.
  `search_creator_videos` returns one quote per video and
  `get_creator_moment` about 90 seconds, each with a link to the original. No
  tool returns the whole transcript of a video that is not in your own library.
- **Takedown.** Creators and rights holders can ask for removal at
  https://savedthat.app/dmca or hello@savedthat.app. Removed content is not
  returned by any tool and disappears from every public page.

## Data

- The servers receive only the requests Claude sends to them, never the rest of
  your conversation. When you are signed in, a record of each request is kept
  with your account: the tool, the time, the assistant, the search text or the
  video link, and the size of the answer. It is deleted with your account.
- The public server reads SavedThat's public transcript index only.
- The library server reads and writes only the signed-in account's own library
  and queue. It cannot delete videos, transcripts or accounts.

Privacy policy: https://savedthat.app/privacy
Terms: https://savedthat.app/terms
Support: hello@savedthat.app

## Manual install

    /plugin install savedthat --marketplace limerentt/savedthat-claude-plugin

## Repository layout

    .claude-plugin/plugin.json     plugin manifest
    .claude-plugin/marketplace.json  single-plugin marketplace for one-step install
    .claude-plugin/icon.png        listing icon
    .mcp.json                      remote MCP server definition
    SETUP.md                       connection guide Claude follows after install
    skills/search-saved-videos/    how to find a moment in a saved library
    README.md                      this file

SavedThat is operated by Polev Digital FZ-LLC (RAKEZ, UAE). SavedThat is not
affiliated with YouTube, Instagram or TikTok.
