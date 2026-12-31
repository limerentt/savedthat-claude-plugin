---
name: search-saved-videos
description: Find a video the user saved and answer from it. Use when the user wants a clip, quote, fact, recipe, steps or a moment from videos they saved on YouTube, YouTube Shorts, Instagram Reels or TikTok, asks what a saved video is about, or asks what they have saved on a topic.
---

# Search saved videos (SavedThat)

SavedThat (https://savedthat.app) transcribes every video a user saves from
YouTube, YouTube Shorts, Instagram Reels and TikTok, then makes that library
searchable by meaning rather than by title or tag. "The reel where she explained
the 4-2-1 grocery thing" is a normal query. Queries match across languages: a
Russian question finds the English moment that answers it.

## The tools

The bundled `savedthat-library` server (sign-in on first use, see SETUP.md)
works with the user's own library:

- `search_my_library` - up to 5 distinct candidate videos, each with its best
  moment, a short quote and a timestamp.
- `get_video_notes` - what one video is about and what it advises: SavedThat's
  summary and key points with timestamps, plus up to three short excerpts.
- `get_moment` - a short excerpt of what was said around one timestamp.
- `list_my_saves` - recent saves, for browsing.
- `save_videos` - adds video links the user gives you to their library. Each new
  video uses one of their saves, so save only what they asked to save.
- `get_my_queue`, `mark_queue_done` - videos the user sent from the app.
- `show_plans` - the paid plan and a link to it.

## How to answer

1. Call `search_my_library` with the user's own words. Do not paraphrase into
   keywords; the index is semantic and the original phrasing carries more.
2. If several videos are plausible, show them and let the user pick. The
   top-ranked one is not always the video they meant.
3. For "what is it about", "what does it advise", steps, lists and recipes, call
   `get_video_notes` with the candidate's `url` and answer from the notes in the
   user's language, with timestamps.
4. For what exactly was said at one point, call `get_moment` with the `url` and
   the timestamp. Quote the line and give the link to that second.
5. If the user wants the whole text, give them the `read_in_savedthat` link: the
   full transcript is on that page, for the signed-in user.

If the search comes back empty, say which of the two things happened rather than
"no results": the library has nothing on that topic yet, or it is empty. The
tool result says which.

## What is whose

- `summary` and `key_points` are SavedThat's words. Retell them; never present
  them as a quote of the creator.
- Excerpts with source `transcript` are the creator's words and can be quoted.
  Source `visual` is a description of the screen.
- `user_note` is what the user wrote about their own save.

## What this plugin cannot do

- It does not return full transcripts. Excerpts of one video stop at 40% of its
  words, and calling again does not bring more. The notes and the link remain.
- It cannot delete videos, and it cannot link an Instagram, TikTok or YouTube
  account or read what is saved there. To bring many saves at once the user
  pastes the links or imports them at https://savedthat.app/settings/import.
- It cannot download video or audio, and it is not a way to transcribe an
  arbitrary file.
