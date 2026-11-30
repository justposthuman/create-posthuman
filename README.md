# create-posthuman

**A marketing folder for your own AI agent.** It learns how you sound, keeps your ideas, makes the pictures and
clips, checks every post before you see it, and schedules them. Everything lives on your computer as plain files, so
the next chat starts knowing what the last one learned.

```
npx create-posthuman my-brand
cd my-brand
claude            # or codex, cursor: any agent that reads AGENTS.md
> get to know me
```

Free and open source (MIT). Works with Claude Code, Codex, Cursor and anything else that reads `AGENTS.md`.

## Why

Asking a chat to "write my posts" gives you posts that sound like a chat wrote them, and next week it has forgotten
everything. This folder fixes both:

- **It starts by getting to know you.** It reads your links, asks what posting is for, and goes through your real
  posts one at a time ("so me" / "not me"). That becomes `brand/voice.md`.
- **It keeps learning.** Every edit you make and every post that did well turns into a line in your voice file.
- **It checks its own work.** Before you see a draft, two checks run on it: one makes sure the post gives the reader
  something real (a story, a tip, a number), the other strips the phrases that give AI writing away. Each platform's
  length limits are checked too, thread by thread.
- **It's all yours.** Plain Markdown files you can read, edit and commit. Your media keys stay in this folder.

## What's inside

- **Studio**, the folder's own page in your browser (`node tools/studio.mjs`, on this computer only): your week of
  posts, each shown the way each platform will show it. Edit, approve, drop, ask for a rewrite, or press
  **Humanize**.
- **Your stuff:** point it at the folders where your screenshots, clips and projects already are. Your agent pitches
  a post for each, and your projects' commits this week become real numbers to post about.
- **Media, with your own keys** (all optional, one is enough to start): short clips cut from a long video, captions
  burned into clips, carousels, photo edits, voiceovers, images and video. Works with OpenAI, fal, ElevenLabs,
  Google Gemini, Pexels (free stock), Higgsfield, Runway, Luma and Replicate. Each recipe says what it costs.
- **An ideas inbox**, one line per idea, that turns into a week of posts when you ask.
- **More than one brand**, if you post for several: each gets its own voice and rules.

## Posting

The folder does the thinking; [Posthuman](https://justposthuman.com) does the posting. It's a scheduler your agent
connects to through MCP (the folder's `.mcp.json` already points at it): it puts posts in your free times, posts them
to every network, tells you if one fails, and brings the numbers back so the folder can learn from them.

- Works today: X, Bluesky, Mastodon, Telegram, Discord, Nostr, Lemmy, YouTube, LinkedIn and newsletters (Buttondown).
  Instagram, Facebook, Threads, TikTok and Pinterest are waiting on each platform's approval.
- Free: 2 accounts and 20 posts a month (every network except X). Full plan: $19 a month for 10 accounts.
- Setup for your agent: [justposthuman.com/with](https://justposthuman.com/with).

Posthuman never sees your media keys, your voice file or your ideas: only the posts you schedule.

## Options

`--name "Brand name"` (default: from the folder name) · `--url https://your-posthuman` (default
https://justposthuman.com).

## What you get

```
AGENTS.md    how your agent works here (CLAUDE.md points to it)
brand/       about.md · voice.md · past-posts.md · accounts.md · sources.md
ideas/       inbox.md
posts/       one file per post: the words per account, when, and how it did
library/     pictures, clips and audio, listed in INDEX.md
recipes/     step by step: photo → video, voiceover on a clip, images for empty days
tools/       Studio, the checks, the media tools (Node 18+; the clip tools use ffmpeg)
```

## This repo

- `bin/create.mjs` copies `template/`, fills in the name and address, and renames `_gitignore` / `_env.example` /
  `_mcp.json` to their dot names (npm drops dotfiles from packages).
- `template/` is what people get. `AGENTS.md` is the heart of it.
- `npm test` makes a folder in a temp directory and checks the copy and every tool (dry runs, plus a real ffmpeg mix
  on a generated clip). It needs no keys and sends nothing.

Issues and pull requests welcome.
