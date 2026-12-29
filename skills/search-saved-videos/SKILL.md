---
name: search-saved-videos
description: Find the exact saved video and timestamp where something was said. Use when the user wants a clip, quote, fact, recipe step or moment from videos they saved on YouTube, YouTube Shorts, Instagram Reels or TikTok, or asks what they have saved about a topic.
---

# Search saved videos (SavedThat)

SavedThat (https://savedthat.app) transcribes every video a user saves from
YouTube, YouTube Shorts, Instagram Reels and TikTok, then makes that library
searchable by meaning rather than by title or tag. "The reel where she explained
the 4-2-1 grocery thing" is a normal query. Queries match across languages: a
Russian question finds the English moment that answers it.

## Which server answers which question

This plugin bundles the public SavedThat MCP server (`savedthat`), which knows
the product and the public transcript index:

- `get_product_info` - what SavedThat is, supported platforms, plans, links.
- `get_public_transcript` - the opening excerpt of a transcript for one video
  URL that SavedThat has already processed, plus the link to its public page.

The bundled `savedthat-library` server (`https://savedthat.app/api/mcp/me`,
sign-in on first use, see SETUP.md) works with the user's own library. Reach for
these first whenever the question is about the user's own saves:

- `search_my_library` - returns up to 5 distinct candidate videos, each with its
  best moment, a quote and a timestamp.
- `get_moment` - a focused transcript window around one timestamp.
- `list_my_saves` - recent saves, for browsing.
- `get_my_transcript` - the whole transcript, when the user asks for all of it.
- `save_videos` - adds video links the user gives you to their library. Each new
  video uses one of their saves, so save only what they asked to save.

It also has the queue of videos sent from the app (`get_my_queue`,
`mark_queue_done`), creator libraries (`show_creators`, `search_creator_videos`,
`get_creator_moment`) and the plan (`show_plans`).

## How to answer a "where did I see that" question

1. Call `search_my_library` with the user's own words. Do not paraphrase into
   keywords; the index is semantic and the original phrasing carries more.
2. Show the candidates. The top-ranked one is not always the video the user
   meant, and the quote plus thumbnail is what lets them recognise it.
3. Once the user picks one, call `get_moment` with that candidate's `url` and
   the timestamp, and answer from the returned window. Quote the line, then give
   the deep link so they can jump to the second it was said.
4. Reach for `get_my_transcript` only when the user asks for the entire thing:
   a long podcast transcript is tens of thousands of words.

If the search comes back empty, say which of the two things happened rather than
"no results": the library has nothing on that topic yet, or it is empty. The
tool result says which, and `list_my_saves` shows what is actually in there.

## What this plugin cannot do

- It cannot delete videos, and it cannot link an Instagram, TikTok or YouTube
  account or read what is saved there. To bring many saves at once the user
  pastes the links or imports them at https://savedthat.app/settings/import.
- It cannot download video or audio, and it is not a way to transcribe an
  arbitrary file.
- Public transcripts come back as excerpts. The tools return the
  full text only for a video in the signed-in user's own library.
