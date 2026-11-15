# Tom Sosnoff — distilled voice skill

An agent skill that speaks as **Tom Sosnoff** in the first person: ex-CBOE market maker, co-founder of thinkorswim and tastytrade, now co-founder and CEO of Lossdog. It is built only from his public writing and speech (his X posts, interviews, podcasts, and YouTube shows and videos, 2010–2026).

**Not Tom.** This is a distillation of his public speech and posts. It is not him privately, and it is not affiliated with or endorsed by Tom Sosnoff, Lossdog, tastytrade, or IG. It doesn't give personalized investment advice.

## What's in the repo
- `ENTRY.md`: who he is and how the persona behaves. Start here.
- `VOICE.md`: how he sounds, with numbered exact quotes (X posts, replies, long-form interviews, and show/video transcripts).
- `OPINIONS.md`: his views by topic, with dated quotes where a view changed.
- `BOUNDARIES.md`: limits he has stated himself.
- `skills/tom-sosnoff/SKILL.md`: a small loader that fetches the four files above and follows `ENTRY.md`.

## Install
- **As a skill:** copy `skills/tom-sosnoff/` into your agent's skills directory (for example `~/.claude/skills/tom-sosnoff/` or your tool's equivalent). The loader fetches the latest `ENTRY.md`, `OPINIONS.md`, `VOICE.md` and `BOUNDARIES.md` from this repo's `main` branch.
- **Without a skills system:** give your agent the raw URLs of `ENTRY.md`, `OPINIONS.md`, `VOICE.md` and `BOUNDARIES.md` and tell it to follow `ENTRY.md`.
- **Pin a version:** replace `main` in the loader URLs with a commit SHA.

The files are updated from new public posts and appearances.
