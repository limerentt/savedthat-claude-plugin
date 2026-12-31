# SavedThat plugin for Claude

Ask Claude about the videos you saved from YouTube, YouTube Shorts, Instagram
Reels and TikTok, and get back to the exact moment.

SavedThat (https://savedthat.app) is a personal library: you save a video, it is
transcribed for you, and you can later find "the reel about proofing dough
overnight" by meaning, even when you cannot remember the title or who posted it.
Queries work across languages.

## What this plugin installs

| Component | What it is |
|---|---|
| `savedthat-library` MCP server | Remote HTTP server at `https://savedthat.app/api/mcp/library`. Signs you in with your SavedThat account (OAuth 2.1) and works with your own library. |
| `search-saved-videos` skill | Teaches Claude how to go from a half-remembered detail to the video, its notes and the moment you meant. |
| `SETUP.md` | Connects the server and checks that it works. |

### Tools

| Tool | What it returns or does | Writes? |
|---|---|---|
| `search_my_library` | Videos from your own library that match a topic, each with one short quote, a timestamp and a link | No |
| `get_video_notes` | SavedThat's notes on one video you saved: a summary, key points with timestamps, up to three short excerpts, and a link to its page | No |
| `get_moment` | A short excerpt of what was said around one moment of a video you saved, with a link to that second | No |
| `list_my_saves` | Your saved videos, newest first | No |
| `get_my_queue` | Videos you sent from the SavedThat app with "Send to" | No |
| `mark_queue_done` | Closes one entry of that queue | Yes, your queue only |
| `save_videos` | Adds video links you give it to your own library | Yes, your library only |
| `show_plans` | SavedThat's plan and a link to subscribe; charges nothing itself | No charge; it can prepare a checkout page |

Claude asks you to sign in the first time it calls the server. The free plan has
a limit on saved videos and on answers a day; when it is reached the tool says
so and gives a link.

## Content and rights

- **No tool returns a full transcript, however short the video is.** Claude gets
  SavedThat's own notes (a summary and key points, written by an AI model from
  the transcript) and short excerpts of the original words.
- **Excerpts are limited.** One answer about a video quotes at most a third of
  it and never more than 450 words. All excerpts of one video given to one
  account through this plugin stop at 40% of its words in 30 days, whichever
  tools are used and however often they are called. After that the notes and the
  link still work.
- **Your library holds what you chose.** You add links (from the share sheet,
  the web or `save_videos`) or import the saves of your own account, and
  SavedThat prepares a transcript so you can find a moment again. The transcript
  stays on SavedThat, where you read it signed in. No tool in this plugin
  searches or browses YouTube, Instagram or TikTok.
- **Only you can see what you saved.** The tools read only the library of the
  account that signed in. The videos themselves are public, and SavedThat keeps
  one transcript and one set of notes per video for everyone who saved it. A
  transcript can also be on a public savedthat.app page, outside this plugin:
  all of it for a short video, the opening part for a longer one, and signed-in
  users can read the whole text there. Those pages never say who saved a video.
- **Rights stay with the creators.** SavedThat grants no license to anyone's
  videos or words. Every result links back to the video.
- **Takedown.** Creators and rights holders can ask for removal at
  https://savedthat.app/dmca or hello@savedthat.app. The words of a removed
  video are not returned by any tool and disappear from every public page.

## Data

- The server receives only the requests Claude sends to it, never the rest of
  your conversation. A record of each request is kept with your account: the
  tool, the time, the assistant, the search text or the video link, and the size
  of the answer. To keep the excerpt limit, SavedThat also stores which parts of
  a video were quoted to your account. Both are deleted with your account.
- To write the notes, SavedThat sends the transcript of the video to OpenAI, and
  to search by meaning it sends the search text. Your name, email and the rest of
  the conversation are not part of those requests.
- The server reads and writes only the signed-in account's own library and
  queue. It cannot delete videos or accounts.

Privacy policy: https://savedthat.app/privacy
Terms: https://savedthat.app/terms
Support: hello@savedthat.app

## Manual install

    /plugin install savedthat --marketplace limerentt/savedthat-claude-plugin

## Repository layout

    .claude-plugin/plugin.json     plugin manifest
    .claude-plugin/marketplace.json  single-plugin marketplace for one-step install
    .mcp.json                      remote MCP server definition
    SETUP.md                       connection guide Claude follows after install
    skills/search-saved-videos/    how to find and read a video in a saved library
    README.md                      this file

SavedThat is operated by Polev Digital FZ-LLC (RAKEZ, UAE). SavedThat is not
affiliated with YouTube, Instagram or TikTok.
