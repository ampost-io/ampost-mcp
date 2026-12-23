# Ampost MCP server

[![Listed on HookMCP](https://hookmcp.com/badge.svg)](https://hookmcp.com)
[![Ampost MCP connector](https://glama.ai/mcp/connectors/io.ampost/mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.ampost/mcp)
[![mcptry](https://mcptry.com/badge/io.ampost/mcp)](https://mcptry.com/servers/io.ampost/mcp)

The official remote [MCP](https://modelcontextprotocol.io) server for
[Ampost](https://ampost.io?ref=github), the social media publishing API. Your AI agent can post,
schedule, queue and analyze posts on Instagram, Facebook, LinkedIn, Threads, TikTok, X, YouTube, Pinterest,
Bluesky, Telegram and Discord through one connection.

```text
https://api.ampost.io/mcp
```

Ampost hosts the server: there is nothing to install or run. It speaks Streamable HTTP and signs you
in with OAuth, or takes an API key. This repo holds its listing and client configs; the server code
lives in Ampost itself.

One message in Claude, one call to the server, and the post is live:

<p>
  <img src="assets/claude-post.png" alt="Claude posts to Bluesky with the Ampost MCP server: it lists the accounts, then publishes the post" width="560">
  <img src="assets/bluesky-post.png" alt="The post on Bluesky" width="420">
</p>

## Connect

You need an [Ampost account](https://ampost.io/register?ref=github). The Free plan works; scheduling
and queues need a paid plan ([pricing](https://ampost.io/pricing?ref=github)).

**Claude Code**

```bash
claude mcp add --transport http --scope user ampost https://api.ampost.io/mcp
```

Then run `/mcp`, pick `ampost` and sign in in the browser. Choose Publish and read to let the agent post, or Read only. Want skills too? The
[`ampost-skills`](https://github.com/ampost-io/ampost-skills) plugin adds this server and seven
ready-made skills (post everywhere, blog to posts, schedule a week, and more).

**Claude (claude.ai and the apps)**: Settings, Connectors, Add custom connector, URL
`https://api.ampost.io/mcp`.

**ChatGPT**: turn on developer mode and add a custom connector with the URL `https://api.ampost.io/mcp`; it signs in with your Ampost account.

**Cursor**: the Add to Cursor button in the [Cursor guide](https://ampost.io/docs/mcp/cursor?ref=github), or put this in `.cursor/mcp.json`:

```json
{ "mcpServers": { "ampost": { "url": "https://api.ampost.io/mcp" } } }
```

**VS Code** (1.102 or later, with GitHub Copilot): add this to `.vscode/mcp.json`, then sign in when the server starts:

```json
{ "servers": { "ampost": { "type": "http", "url": "https://api.ampost.io/mcp" } } }
```

**Gemini CLI**

```bash
gemini extensions install https://github.com/ampost-io/ampost-mcp
```

**Codex**

```bash
codex mcp add ampost --url https://api.ampost.io/mcp
codex mcp login ampost
```

Windsurf, Devin and other clients: the
[install guide](https://ampost.io/docs/mcp/install?ref=github).

### With an API key

For CI, headless agents or clients without OAuth, create an
[API key](https://ampost.io/app/settings/api-keys?ref=github) and send it as a header:

```text
Authorization: Bearer amp_live_YOUR_KEY
```

A key can be read-only or scoped to what the agent needs.

## How Ampost MCP compares

What to check in a social media MCP server, and where Ampost stands:

| | Ampost MCP | Why it matters |
| --- | --- | --- |
| Hosting and sign-in | Remote at `https://api.ampost.io/mcp`, OAuth sign-in or an API key | A self-hosted server runs on your machine with tokens in a config file; a remote one with OAuth works in Claude and ChatGPT on the web and phone, and you can revoke it |
| Platform approvals | Meta App Review (Instagram, Facebook, Threads), TikTok Direct Post audit, Google-verified YouTube app | Posting to accounts beyond your own needs each platform's review; with Ampost you post through its reviewed apps instead of getting your own |
| Networks | 11: Instagram, Facebook, LinkedIn (personal profiles), TikTok, Threads, X, YouTube, Pinterest, Bluesky, Telegram, Discord | TikTok, LinkedIn and X are where servers' lists differ |
| Safety | `posts_validate` checks a post against each platform's rules before anything is published; per-account results and errors come back to the agent | Mistakes show up before they reach your audience |
| Price | Free plan included; scheduling and queues on paid plans | You can try it with a real account before paying |

Side-by-side with 13 named servers: [social media MCP servers compared](https://ampost.io/compare/social-media-mcp-servers?ref=github).
TikTok in detail (privacy levels, consent, drafts to the inbox): [TikTok MCP](https://ampost.io/solutions/tiktok-mcp?ref=github).

## Tools

48 tools. The three approval tools (Posts) are listed only where approval mode is on. `posts_create`, `posts_import_csv`, `posts_publish`, `posts_retry`, `posts_approve`, `accounts_connect`,
`platform_sets_create`, `webhooks_create` and `feedback_submit` take an idempotency key, so a retried
call never acts twice.

### Posts

- `posts_create`: create a post for one or more platforms, as a draft, scheduled, queued or published now.
- `posts_validate`: check a `posts_create` request without creating, counting or publishing anything.
- `posts_publish`: publish a draft or scheduled post to all its accounts now.
- `posts_update`: change a draft or scheduled post.
- `posts_get`: get one post with its status and the result per account (`publishedUrl`, errors).
- `posts_list`: list your posts, newest first.
- `posts_retry`: publish again to the accounts that failed.
- `posts_discard` (formerly posts_delete): discard a post that has not been published, including a scheduled one.
- `posts_unpublish`: take a published post down from the platforms.
- `posts_edit_published`: replace the text of a published post on the platforms that allow it.
- `posts_import_csv`: create many posts from a CSV file, one post per row (`dryRun` first).
- `posts_submit`: submit a draft for approval, with the time it should publish.
- `posts_approve`: approve a post that waits for approval: it is scheduled or published.
- `posts_reject`: reject a waiting post, with a reason its author reads.

### Media

- `media_upload_direct`: upload a file the agent has; it PUTs the file itself, the user does nothing.
- `media_upload_create`: get a page link where the user uploads files from their device.
- `media_upload_status`: read an upload: pending, completed with its files, failed or expired.

### Accounts

- `accounts_list`: list your social accounts and their health (can post, needs reconnect).
- `accounts_get`: get one social account, including revoked ones.
- `accounts_connect`: create a short-lived Ampost-hosted link that connects a social account.
- `accounts_connect_status`: read the status of a connection request.
- `accounts_disconnect`: disconnect an account and revoke Ampost's access at the platform.
- `accounts_list_boards`: list a Pinterest account's boards.
- `accounts_set_board`: set the board Pins go to, or create a new one.
- `accounts_set_analytics`: turn analytics on or off for an X account.

### Platforms and platform sets

- `platforms_list`: every platform with its rules: text length, media, first comments, threads and options.
- `platform_sets_list`: list your platform sets (groups of accounts), default set first.
- `platform_sets_get`: get one platform set.
- `platform_sets_create`: create an empty platform set.
- `platform_sets_update`: rename a platform set.
- `platform_sets_delete`: delete a platform set and revoke its accounts.

### Queue

- `queue_get`: get a platform set's queue: time zone and weekly slots.
- `queue_update`: set the queue's time zone or weekly slots.
- `queue_slots`: preview the queue's next slot times and the posts holding them.

### Analytics

- `analytics_overview`: per account and in total: posts, views, reach, likes, comments, shares, saves and followers.
- `analytics_posts`: metrics of your published posts, per account.
- `analytics_followers`: follower count per account, one snapshot a day.

### Webhooks

- `webhooks_list`: list your webhooks.
- `webhooks_get`: get one webhook with its state and failure count.
- `webhooks_create`: send post and account events to an https URL.
- `webhooks_update`: change a webhook's URL or events, turn it on or off, or rotate its secret.
- `webhooks_delete`: delete a webhook and its delivery log.
- `webhooks_test`: send a signed test event and return your URL's response.
- `webhooks_deliveries_list`: the webhook's delivery log, newest first.
- `webhooks_redeliver`: send a past event again.

### Workspace and help

- `workspace_get`: the workspace this connection acts in, your role and its members.
- `docs_search`: search the Ampost docs.
- `feedback_submit`: send the Ampost team a bug report or a suggestion.

Try: "List my Ampost platforms", "Post this to all my accounts tomorrow at 9:00", "How did my posts
do this week?"

## What's in the repo

```text
server.json             the entry in the official MCP Registry (io.ampost/mcp)
.mcp.json               client config for Claude Code, Cursor and other clients
gemini-extension.json   Gemini CLI extension
assets/                 the screenshots above
```

## Links

- [MCP server docs](https://ampost.io/docs/mcp?ref=github) and [API docs](https://ampost.io/docs?ref=github)
- [Facts](https://ampost.io/facts?ref=github): prices, limits and supported networks
- SDKs: [Node](https://github.com/ampost-io/ampost-node), [Python](https://github.com/ampost-io/ampost-python), [Ruby](https://github.com/ampost-io/ampost-ruby), [Go](https://github.com/ampost-io/ampost-go), [CLI](https://github.com/ampost-io/ampost-cli)
- Automation: [n8n node](https://github.com/ampost-io/n8n-nodes-ampost), [Make app](https://github.com/ampost-io/make-ampost)
- [Privacy](https://ampost.io/privacy?ref=github) and [terms](https://ampost.io/tos?ref=github)
- Support: support@ampost.io

MIT licensed (this repo's configs and docs).

<!-- mcppedia-verify-40e2e35b0f09970883fb2895e929eaed -->
