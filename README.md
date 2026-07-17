# SkillGather

Turn every meetup into AI skills you keep.

Matched tables of solo founders. AI builds the agenda from who is coming, records the session with consent, and ships an installable skills pack. Packs accumulate into a skill passport: proof of what you can do, earned in rooms.

**Live:** https://skillgather.alfonsojbro.workers.dev

## Contents
- `landing/index.html` - the landing page (single file, deployed as a Cloudflare Worker with static assets)
- `skillgather-strategy.md` - market research, competitor gaps, blue-ocean strategy, positioning, pilot plan

## Deploy
```
cd landing
npx wrangler deploy
```
(wrangler.toml: name "skillgather", [assets] directory pointing at the folder with index.html)

## Waitlist
The form posts to MailerLite (group "SkillGather Waitlist", double opt-in).
