---
name: setup-savedthat
description: Connect the SavedThat MCP server. Use when the SavedThat plugin has just been installed, when its tools are missing, or when the user wants Claude to work with the videos they saved.
---

# Setting up SavedThat

The plugin ships with one server, `savedthat-library`. It works with the user's
own library and asks for a SavedThat sign-in on first use.

## 1. Sign in

`.mcp.json` registers the server at:

    https://savedthat.app/api/mcp/library

It uses OAuth 2.1. Claude Code and Cowork prompt for the browser sign-in the
first time a tool on it is called; if the prompt was dismissed, run the plugin's
MCP authentication again (`/mcp` in Claude Code). The user signs in with the
SavedThat account whose library should be searchable. Someone without an account
can create one on the same page.

After authorising, `tools/list` shows `search_my_library`, `get_video_notes`,
`get_moment`, `list_my_saves`, `save_videos` and the others listed in README.md.

Always use the apex host `savedthat.app`. The `www` host answers with a 308
redirect, and the redirect drops the Authorization header, which shows up as a
connector that authorises and then behaves as if it never did.

## 2. Check it works

Ask for something the user knows they saved, for example "find the video where
someone explained Stripe webhooks". A working setup returns candidate videos
with a short quote and a timestamp each. An empty library returns a message
saying so and how videos are added.

## Troubleshooting

- **The tools are missing**: check that the MCP server is enabled for this
  project. The endpoint speaks Streamable HTTP JSON-RPC and answers `GET` with
  405 by design, so a browser showing "405" means the server is up.
- **No results, ever**: the account signed in through OAuth may not be the one
  holding the saves. Call `list_my_saves`; an empty list means an empty library.
- **Authorisation loops**: confirm the URL is the apex host and ends in
  `/api/mcp/library`.
- **An answer says a limit is used up**: that account is on the free plan. The
  message says when the next answer is available and links to the plan.
- Anything else: hello@savedthat.app.
