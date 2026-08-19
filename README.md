# 心情快递 · Feeling Card

Clickable demo of **心情快递 (Mood Express)** — a TikTok DM feature where AI reads your day,
draws a cartoon portrait of how you're feeling, and turns it into a card you send a friend
to open a conversation.

Open `index.html` in a browser. No build step, no dependencies.

## Flow

| # | screen | what you can do |
|---|--------|-----------------|
| 1 | DM 入口 | tap the ✦ button in the composer |
| 2 | 正在感应 | AI reads the day; auto-advances |
| 3 | 选一张 | drag / tap the dots to pick, 换一批 to reroll, 编辑 to open the tone dial |
| 4 | 已寄出 | the card lands and is read; tap it to see Julia's side |
| 5 | 打开 | 先抱一下 or 问问 TA 怎么了 — these build different threads |
| 6 | 接话 | the conversation the card opened |

POV switches (you ⇄ Julia) are marked with a full-screen interstitial — that's demo
scaffolding, not product UI.

## The tone dial

`编辑` opens a sheet with a three-stop dial — 我还行 / 有点低落 / 不太好. The premise is that
the hard part of sending 今天有点难过 isn't the wording, it's how much to admit. One drag
rewrites the title, the note, the mood chip and the card's accent together, and the change
follows through to screens 4–6.

## Known gaps

- Only candidate 1 has art; 2–4 are labelled placeholders.
- The portrait does not redraw per tone stop (subtle CSS grade only).
- Copy for dial stops 0 and 2 is placeholder.
- The message composer is non-functional on every screen.

## Assets

`assets/` holds real exports from the Figma file `jcMGVvZUD4j0fU8ZDv0hyD`
(section 6:280). They're committed because Figma's MCP asset URLs expire after 7 days.
