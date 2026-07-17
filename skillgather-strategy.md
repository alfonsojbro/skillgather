# SkillGather — The Proof-of-Skill Network
## Discovery & Blue Ocean Strategy

**Mission:** anyone can run a one-person company. They just need to learn a little more about the areas they're missing, complement each other at the table, and let AI do the rest. SkillGather exists to make that empowerment systematic: matched tables where founders trade their strong areas, packs that install the exchange, and a passport that proves the person is becoming a full-stack founder.

**Positioning (v2, adopted):** SkillGather is the proof-of-skill network. Professionals find their ideal meetup anywhere, AI builds an attendee-aware agenda, sessions are recorded with consent, and every meetup ships an **installable AI skills pack**. Each pack collected becomes part of a portable, verifiable **skill record earned in rooms**: LinkedIn shows who you know, certificates show what you paid for, SkillGather shows what you can do, with the session receipts attached.

**Consumer message (landing page):** "Collect real AI skills at real meetups."
**Category (strategy):** proof-of-skill network / cross-event skill identity layer.
**Pilot market:** Bali first for density and founder presence, worldwide framing from day one. **Pilot niche (adopted):** solo founders — forced generalists who need every AI skill, already pay for masterminds, and overlap heavily with the loneliness-economy demand signal. Broaden by profession only after tables consistently fill. **Date:** July 2026

---

## 1. Market Trends (why now)

| Trend | Signal | Implication |
|---|---|---|
| **Meetup.com is bleeding** | Organizer fees jumped to $25–45/mo per seat, discovery favors big generic groups, roadmap stagnant. Alternatives (Heylo, Luma, Group.app) growing fast. | Organizers are actively shopping for a new home. Distribution window is open. |
| **IRL / loneliness economy boom** | $800M+ invested in real-life connection startups; consumer IRL VC up 25%; curated dinners (Timeleft-style), sober clubs, Tinder testing an events tab. "Friction-maxxing" is a named 2026 trend. | Investors and consumers are primed for in-person products. |
| **AI meeting intelligence is huge — but virtual-only** | Market ~$740M in 2026 → $3.5B by 2035 (18.75% CAGR). Leaders (Granola, Fathom, Otter) focus on Zoom/Teams calls. The differentiator shifted from transcription to **structured outcomes** (decisions, action items, owners). | Nobody applies "structured memory" to **in-person group events**. That's your white space. |
| **AI upskilling urgency** | ~80% of workers need AI-related retraining within 12–18 months; in-person cohorts measurably outperform passive content; 75% of execs raising AI training budgets. | "Leave every session with usable AI skills" is a message with massive tailwind — even in a broad professional-meetup play. |
| **Bali specifics** | Dense, transient professional population. Events run through WhatsApp/Telegram/Facebook groups + coworking hubs (Dojo, Outpost, Hub Bali, Livit) — fragmented, no single discovery layer, zero content capture. | Perfect pilot: high event density, tech-forward audience, weak incumbent tooling. Nomads who leave seed other cities. |

---

## 2. Competitor Gap Map

| Player | What they own | What they miss (your opening) |
|---|---|---|
| **Meetup** | Brand, group inventory | Bad discovery, no AI, expensive, events are attend-and-forget |
| **Luma** | Beautiful event pages, RSVPs, calendars | No matching, no in-room capture, zero post-event value |
| **Eventbrite** | Ticketing, scale | Generic discovery, transactional, no community memory |
| **Heylo / Group.app** | Mobile-first groups, chat | No intelligence layer, no outcomes |
| **Circle / Mighty / Skool** | Online community + courses | Not local, not IRL-first |
| **Granola / Fathom / Otter** | AI notes, structured summaries | Virtual meetings only, individual (not group), no discovery |
| **Timeleft / dinner clubs** | Curated stranger matching | Purely social — no learning outcomes, no professional angle |
| **Bali status quo** (WhatsApp groups, coworking event boards) | Trust, density | Fragmented, unsearchable, nothing persists after the event |

**The unowned loop:** *match → attendee-aware agenda → in-room capture → per-attendee outcomes → session library → richer data → better matching.* Every competitor owns at most one link. Owning the loop creates a **data flywheel**: each session makes matching and agendas smarter — that's the moat Luma can't copy by bolting on a note-taker.

---

## 3. Blue Ocean — ERRC Grid

**Eliminate**
- Infinite generic event feeds (replace with "here are your 3 best-fit groups this week")
- Organizer busywork: agenda writing, recap emails, follow-ups
- Attend-and-forget events with zero residue

**Reduce**
- Discovery noise and FOMO-driven browsing
- Cost/effort of organizing (vs. Meetup's fee-heavy, tool-light model)
- Time-to-belonging for newcomers (session history = instant context)

**Raise**
- Personalization of matching (goals + skills, not just topic tags)
- Tangible post-event value (from "nice vibes" to skills + action plan)
- Continuity: sessions build on each other via group memory

**Create**
- **Attendee-aware AI agendas** — agenda generated from who's actually coming
- **Per-attendee outcome packets** — skills unlocked, personal goals, AI prompts/workflows to use immediately
- **Group memory / session library** — searchable history so prospects preview a group before joining
- **Professional growth graph** — skills accumulated across all events attended, portable across groups

**New value curve:** stop competing as an *event listing* (reach) or a *note-taker* (accuracy). Compete as an **outcome platform for professional gatherings** — you sell what people walk away with, not tickets. Category label to own: **"outcome-based gatherings."**

---

## 4. Ideation (PM / Designer / Engineer)

**Product Manager**
1. AI matchmaker: goals + skill profile → ranked best-fit groups in town, with a fit-score explanation
2. Attendee-aware agenda generator for organizers (the organizer wedge)
3. Post-session Skill Cards + personal action plan per attendee
4. Public session library per group (converts lurkers, SEO/content flywheel)
5. Organizer monetization: free core tools + rev-share on paid workshops (directly undercuts Meetup's model)

**Product Designer**
1. 2-minute conversational onboarding (chat, not forms) capturing goals/skills/availability
2. "Why this group fits you" explainability UI — trust through transparency
3. One-tap recording ritual: visible in-room indicator, verbal consent moment, opt-out per attendee
4. Recap experience: swipeable outcome cards delivered within 2 hours, share-ready
5. Growth timeline: skills and goals accumulating across sessions (retention loop)

**Software Engineer**
1. Phone-as-recorder capture: single device, diarization + optional speaker enrollment (no hardware)
2. RAG pipeline over each group's session history ("ask the group's memory")
3. WhatsApp/Telegram delivery of recaps and nudges — Bali runs on WhatsApp, don't fight it
4. Ingest Luma/Eventbrite/Google Calendar feeds to bootstrap event supply without cold-start
5. Privacy architecture: consent registry, on-device pre-processing, PII redaction, per-attendee data deletion

### Top 5 Prioritized

| # | Idea | Why first | Key assumption to test |
|---|---|---|---|
| 1 | **Per-attendee outcome packets** | Core differentiator; testable manually (concierge) at real events this month | Attendees value structured outcomes enough to return / refer |
| 2 | **Attendee-aware agendas for organizers** | Organizers are the distribution channel; solves their prep pain | Organizers will share attendee info and adopt the agenda |
| 3 | **WhatsApp recap delivery + one-tap capture** | Meets Bali users where they are; no app-install barrier | Consent to recording in a social room is obtainable (>80%) |
| 4 | **AI matchmaking with fit explanations** | The discovery hook — but only powerful once outcome data exists | People trust an AI recommendation over their WhatsApp grapevine |
| 5 | **Public session library** | Content flywheel + converts prospects; cheap to ship from #1's output | Prospects actually browse past sessions before joining |

**Sequencing insight: build outcomes before discovery.** Discovery without differentiated supply is just another feed. Outcome data is what makes your discovery unbeatable later.

---

## 5. Risky Assumptions (8 categories)

| Category | Assumption | Confidence | Test |
|---|---|---|---|
| **Value** | Attendees at casual professional meetups want structured outcomes (not just vibes) | Medium | Concierge test: manually deliver outcome packets at 3 partner events; measure opens, replies, repeat attendance |
| **Value** | Organizers see AI agendas as help, not homework | Medium | 5 Mom-Test interviews with Bali organizers; offer to prep their next event |
| **Usability** | People consent to being recorded in a social setting | **Low — top risk** | Run a real event with visible consent flow; target >80% opt-in; test "outcomes only for opted-in speakers" framing |
| **Usability** | 2-min onboarding captures enough signal for good matching | Medium | Wizard-of-Oz matching for first 30 users; measure match satisfaction |
| **Viability** | Someone pays: organizers (SaaS), attendees (premium), or venues/sponsors | Low | Pricing smoke test: 3 offers to the same audience (organizer $29/mo, attendee $9/mo, venue sponsorship) |
| **Viability** | Bali's transient population is a seeding engine, not just churn | Medium | Track whether departing users request the product in their next city |
| **Feasibility** | Diarization/transcription works in noisy open-air Bali venues | Medium-low | Record one real session at Dojo/Outpost; measure word error rate + speaker attribution before building anything |
| **Feasibility** | Phone-only capture is sufficient (no hardware) | Medium | Same test; compare center-table phone vs. two phones |
| **Ethics** | Recording professional conversations won't chill honest discussion; Indonesia PDP Law compliance is manageable | Medium | Consent design review; per-attendee deletion; never train on non-consented audio; legal check on PDP Law |
| **Go-to-Market** | Coworking hubs (Dojo, Outpost, Hub Bali, Livit) will partner as launch channels | Medium | Pitch 4 hubs a free "event intelligence" pilot; need 2 yeses |
| **Go-to-Market** | "Leave with skills, not just contacts" messaging converts | Medium | Landing page smoke test in Canggu nomad groups; measure waitlist conversion |
| **Strategy** | Luma/Heylo could copy features, but not the outcome-data flywheel + local density | Medium | Speed matters: 90-day density goal — 20 groups, 500 outcome packets in Bali |
| **Team** | This is an ops-heavy local business at first; founder presence on the ground is required | High | You're in Bali — advantage. Document playbook from day one for city #2 |

---

## 6. Recommended Wedge & 30-Day Plan

**Wedge:** *"Outcome concierge for Bali professional workshops."* Partner with 3–5 organizers at coworking hubs. You (with AI tooling) handle agenda prep, recording, and outcome packets manually — no platform build yet. Prove the two hardest assumptions first: recording consent and outcome value.

**30 days:**
1. **Week 1:** 5 organizer interviews (Mom Test) + pitch 4 coworking hubs; record one session to validate audio feasibility
2. **Week 2:** Run first concierge event — consent flow, recording, WhatsApp outcome packets within 2 hours
3. **Week 3:** 2 more events with different organizers; launch landing page smoke test in nomad groups
4. **Week 4:** Pricing test on engaged attendees/organizers; decide build vs. iterate based on repeat-attendance and consent-rate data

**Kill criteria:** consent rate <60%, or <20% of attendees engage with their outcome packet, or zero organizers willing to run a second event.

---

## 7. Founder Verdict — makerskills /business-brainstorm filter

**Idea:** AI-native professional meetup platform (match → agenda → capture → outcomes → memory). **Why now:** Meetup collapse + IRL boom + AI-outcome tooling maturity + you're physically in the pilot market.

### Verdict: **Build — but only the 30-day concierge test, not the platform.**
Strong problem, strong wedge, unproven payer and real opportunity cost against Tribed/Gobo. The test costs ~4 weeks and near-zero code; the answer it produces (consent rate + outcome engagement) decides everything. Either way, **steal the outcome-packet angle for Tribed immediately** — Tribed already has `events` and `roundtables` primitives; "every roundtable ends with per-member skill cards" is shippable there now.

| Dimension | Take | Verdict |
|---|---|---|
| 1. Problem | Organizers publicly fleeing Meetup over fees/discovery; attendees get zero residue from events. Real, frequent, quantifiable | ✅ |
| 2. Audience | Bali nomad/founder scene — you're physically inside it, events run through hubs you can walk into | ✅ |
| 3. Wedge | Concierge outcome packets for 3–5 hub organizers; no build needed | ✅ |
| 4. Monetization | Nobody has proven who pays (organizer / attendee / venue). Meetup's $25–45/mo shows organizer willingness exists, but they're fleeing *because* of price | 🟡 |
| 5. Moat | Outcome-data flywheel + local density is real but slow; features copyable by Luma/Heylo in 6 months. Speed + on-ground presence is the near-term moat | 🟡 |
| 6. Portfolio fit | Overlaps Tribed (community + events + roundtables already exist). Risk it's a Tribed feature, not a company — must answer this before committing | 🟡 |
| 7. Distribution | No existing nomad-scene audience; but hubs = borrowable distribution, and your content pipeline (Buffer/carousels) can build it | 🟡 |
| 8. Energy fit | Ops-heavy, IRL, hosting-adjacent for the first 6 months. Only you can score this | ❓ |
| 9. Opportunity cost | Tribed + Gobo are in flight. A third property splits focus — this is the biggest ❌ unless the test is decisive | ❌ |

### Domain check (DNS-level, verify at registrar)
Likely available: **skillgather.com**, **meetyield.com**, **circleoutcomes.com**, **balimeet.com** (pilot-brand only). Taken/parked: outcomely, gatherwise, sessionly, groupmemory, aftermeet, meetgraph.

### Open questions (would change the verdict)
- Consent rate at a real event ≥80%? (kills or greenlights the whole capture premise)
- Do organizers run a *second* event with you unprompted?
- Is this a standalone company or Tribed's "IRL events intelligence" module?

### If you don't build it — angle to steal
- **Tribed:** per-member outcome packets after roundtables/events; group memory as a coach-community feature; "skills unlocked" growth timeline for members
- **Gobo:** session-recap engine as an upsell for workshop-running local businesses

## 8. Adopted Strategy — The Proof-of-Skill Network (v2)

### Why the pivot from "outcome platform" to "proof-of-skill network"
The skills pack ("meetups ship installable Claude-ready skill files") is the right consumer wedge: concrete, viral (every shared skill file carries the brand to non-attendees), and unowned. But a pack alone is a feature Luma could bolt on. The durable blue ocean is the layer underneath: **cross-event attendee identity**. Eventbrite and Luma know registrations; they have no idea what attendees can do. Owning the record of capabilities earned in person, verified by session history, is a moat that requires the identity layer, not an AI recap button.

### The three-sided revenue model (replaces the single shaky payer from Section 5)
| Side | What they buy | Why they pay |
|---|---|---|
| **Attendees** | Premium skill record: full session library access, pack updates from missed sessions, cross-city collection | The record compounds in value with every event; losing it costs more than the subscription |
| **Organizers** | Free core, paid pro: attendee-aware agendas, recording pipeline, branded skill packs | Packs give their community a reason to return; retention is the #1 organizer pain driving the Meetup exodus |
| **Employers / clients (later)** | Search people by demonstrated skill, with receipts | Hiring signal stronger than certificates: proof the person worked the problem in a room |

### Sequencing (each phase funds and de-risks the next)
1. **Concierge pilot (now, 30 days):** run packs manually at 3 to 5 partner events. Tests the two kill-risks from Section 5: recording consent rate and pack engagement.
2. **Organizer tools (months 2 to 4):** self-serve pipeline so any organizer anywhere can ship packs. Organizers become the distribution channel; every event seeds attendee accounts.
3. **Skill passport (months 4+):** attendee profiles aggregate packs across groups and cities; collection mechanics ("skill hunting") drive cross-event attendance; network effects begin.

### Brand narrative: second brain to second brain
The emotional story on top of the mechanics: at a SkillGather meetup, everyone voluntarily brings a slice of their second brain to the room, and AI packages the exchange so everyone leaves with a piece of everyone else's, installed. The session is the consent boundary; that is what makes peer-to-peer knowledge transfer acceptable where "plug into someone's AI and extract their knowledge" never would be. Tagline territory: "Show up with your second brain. Leave with a piece of everyone else's."

Future feature this unlocks (phase 4, after the passport): members publish personal skills to their passport profile, and meetups become skill trading floors where attending a session is the price of admission to someone's expertise.

### v3 format pivot: hostless matched sessions (adopted)
Instead of recruiting organizers, the platform matches attendees directly into small groups (5 to 6 people, Timeleft-style): we pick the time, venue, people, and generate the agenda; nobody hosts. What this changes:
- **Kills the two-sided cold start.** No organizer supply needed; the AI is the host. The marketplace becomes one-sided (attendee density per city).
- **Loses the organizer distribution channel.** Growth now depends on attendee acquisition and the viral pack artifact. Venue partners (cafes, coworkings) partially replace organizers as a channel: they get guaranteed weekly groups.
- **Revenue model update:** attendees (per-seat or subscription, like Timeleft's proven model) / venues (partnership or minimum-spend deals) / employers (passport search, later).
- **Sequencing update:** phase 2 becomes "self-serve matched sessions per city" instead of organizer tools. The concierge pilot is unchanged and gets easier: founder books a table, matches 5 people from the waitlist, runs the format.
- **New risk to test:** will strangers show up to a table with no named host? Timeleft proves yes for dinners; unproven for skill sessions. Add to pilot metrics: show-up rate for matched sessions.

### Platform-risk hedge
Packs are **Claude-first, not Claude-only**: open format (markdown skill files + MCP-compatible), exportable to any assistant. First-mover advantage in the emerging skills ecosystem without betting the company on one vendor's format.

### What changes vs. v1
- Section 3's value curve stands, with a stronger apex: the "outcome graph" is now the **skill graph**, an identity asset, not analytics.
- Section 5 viability risk drops from Low to Medium: three payer hypotheses instead of one, each testable independently.
- Section 6 wedge is unchanged (concierge test first). The 30-day plan and kill criteria still apply, with one addition: measure whether attendees share their pack with someone who wasn't at the event (viral coefficient of the artifact).
- Section 7 verdict is unchanged: build the concierge test, steal the pack mechanic for Tribed regardless. Tribed's communities, events, and roundtables infrastructure is the unfair speed advantage for shipping phase 2.

## Sources
- [Best Meetup Alternatives for Community Builders 2026 (Odd Circles)](https://www.oddcircles.com/blog/id/97-best-meetup-alternatives-for-community-builders-in-2026-ranked-1767350060222)
- [10 Best Meetup Alternatives in 2026 (Group.app)](https://www.group.app/blog/alternatives-to-meetup/)
- [The State of Meeting Note-Taking 2026 (Laxis)](https://www.laxis.com/blog/state-of-meeting-note-taking-2026/)
- [Best AI Note Taking App 2026 (Rekap)](https://www.rekap.ai/blog/best-ai-note-taking-app-2026)
- [Fortune: the $406B loneliness problem](https://fortune.com/2026/03/20/loneliness-epidemic-gen-z-millennials-460-billion-problem/)
- [Forbes: Founders making money solving adult loneliness](https://www.forbes.com/sites/jodiecook/2026/07/08/the-founders-making-serious-money-solving-adult-loneliness/)
- [IRL Connection Economy: $800M+ invested (LinkedIn)](https://www.linkedin.com/posts/hengxuan_irl-communities-startups-activity-7452901706075648000-9U6t)
- [WEF: Building AI skills through in-person workshops](https://www.weforum.org/stories/2026/06/ai-skills-scale-people-in-the-loop/)
- [Josh Bersin: How AI transforms $400B of corporate learning](https://joshbersin.com/2026/02/new-research-how-ai-transforms-400-billion-of-corporate-learning/)
- [Digital nomad life in Bali 2026 (Zenith Travel)](https://zenithtravel.com.sg/the-ultimate-guide-to-digital-nomad-life-in-bali-2026-edition/)
- [Best Bali coworking spaces (The Wanderlover)](https://thewanderlover.com/best-bali-coworking-spaces/)
