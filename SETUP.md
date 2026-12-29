---
name: setup-savedthat
description: Connect the SavedThat MCP servers. Use when the SavedThat plugin has just been installed, when its tools are missing, or when the user wants Claude to search their own saved videos rather than only public ones.
---

# Setting up SavedThat

The plugin ships with two servers: the public one works with no account, the
library one (`savedthat-library`) asks for a SavedThat sign-in on first use.
Walk the user through whichever they are missing.

## 1. The bundled public server (no account needed)

`.mcp.json` registers `savedthat` at `https://savedthat.app/api/mcp`. It needs
no login and no key. Confirm it is live by calling `get_product_info`; a healthy
server returns a product overview naming the supported platforms.

If the tools are missing after install, check that the MCP server is enabled for
this project, then retry. The endpoint speaks Streamable HTTP JSON-RPC and
answers `GET` with 405 by design, so a browser check showing "405" means the
server is up, not broken.

## 2. The personal library server (optional, recommended)

Searching the user's OWN saves uses the authenticated server, registered in
`.mcp.json` as `savedthat-library`:

    https://savedthat.app/api/mcp/me

It uses OAuth 2.1. Claude Code and Cowork prompt for the browser sign-in the
first time a tool on it is called; if the prompt was dismissed, run the
plugin's MCP authentication again (`/mcp` in Claude Code) or, in Claude apps
that support remote connectors, add the same URL as a custom connector. Sign in with the SavedThat
account whose library should be searchable. After authorising, `tools/list`
gains the library tools: `search_my_library`, `get_moment`, `list_my_saves`,
`get_my_transcript`, `save_videos` and the others listed in README.md.

Always use the apex host `savedthat.app`. The `www` host answers with a 308
redirect, and the redirect drops the Authorization header, which shows up as a
connector that authorises and then behaves as if it never did.

## 3. Check it works

Ask for something the user knows they saved, for example "find the video where
someone explained Stripe webhooks". A working setup returns candidate videos
with quotes and timestamps. An empty library returns a message saying so and
pointing at where videos are added.

## Troubleshooting

- **No results, ever**: the account signed in through OAuth may not be the one
  holding the saves. Call `list_my_saves`; an empty list means an empty library.
- **Authorisation loops**: confirm the URL is the apex host and ends in
  `/api/mcp/me`.
- **"Start your SavedThat trial" on every call**: that account is paywalled.
  Sign in to https://savedthat.app and check the plan.
- Anything else: hello@savedthat.app.
