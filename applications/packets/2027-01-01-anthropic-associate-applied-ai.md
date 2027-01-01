# Associate Applied AI, Rotational Program — Anthropic

**Apply:** https://job-boards.greenhouse.io/anthropic/jobs/5446014008 (also listed on https://www.anthropic.com/careers/jobs) · **Deadline:** not stated (rolling) · **Found:** 2027-01-01

⚠️ **Verification caveat — read before applying.** This session's network policy blocked direct fetches of the Greenhouse detail page (and of every other company's career site tried today). What's confirmed: the posting is live right now on Anthropic's own primary careers page, `anthropic.com/careers/jobs`, which I fetched directly — title, location (San Francisco; a London variant also exists), and this link all come from that real page. The specific qualification text below (minimum bachelor's degree, 0–2 years preferred) comes from several independent third-party ATS mirrors (Accel, Index Ventures, Menlo VC) that all quote identical structured data — consistent, but not something I loaded from Anthropic's own detail page myself. **Confirm the qualifications and that it's still open by opening the link yourself before applying.**

## Match analysis

Going through the stated requirements one at a time:

- **Minimum: Bachelor's degree, or equivalent education/training/experience, in a relevant field.** Strong — BS Computer Science + Cognitive Science, University of Michigan. Degree requirements officially confirmed complete by LSA's Graduation Audit (2026-12-20); official degree date Dec 21, 2026, conferral posted to the transcript Jan 8, 2027. If the application asks for an exact conferral date, use Jan 8, 2027 rather than a vague "December 2026."
- **Strong coding skills in Python, TypeScript/JavaScript, or similar.** Strong on Python (hand-coded: the 5-agent `job-bot-claude` pipeline, the N-gram language model, coursework through EECS 281/376/482). On TypeScript/JavaScript specifically: real, substantial work (Aspera, Dom's Digest, Interview-Me) but **agent-directed, not hand-coded** — Dom owns architecture, product direction, and verification; AI agents write most of the implementation in those stacks. Keep that split explicit in any bullet or answer that touches the web/mobile stack.
- **A record of building and shipping working applications or technical projects.** Strong and on-theme — Dom's Digest (this very briefing pipeline: an autonomous multi-stage system that verifies each candidate opportunity against its live source page before including it, which is a close functional analog to "Applied AI" deployment work) and Aspera (production cross-platform app, three repos, Supabase + Claude API integration).
- **Experience with APIs, SDKs, and integration patterns.** Strong and specific — Claude API/SDK work across multiple projects: structured outputs, agentic tool use, `pause_turn` handling; the job-bot-claude pipeline's Pydantic-validated shared state between agents.
- **Preferred: 0–2 years in software engineering, technical consulting, or solutions architecture; customer-facing technical experience; experience designing/building agents.** Partial. Direct agent-building experience is strong (Aspera, Dom's Digest, job-bot-claude — he's built more agent systems than most new-grad applicants will have). Customer-facing *technical* experience is the real gap: Net Impact Consulting (PM, led a team of 8 on a stakeholder-facing engagement) and SolStove's 60+ customer discovery interviews are the closest analogs, but neither is an enterprise technical-sales motion. **Name this gap directly if asked** rather than stretching the consulting work to sound like it was pre-sales engineering — it wasn't.

**The 1–2 gaps worth addressing head-on:** (1) no formal enterprise customer-facing technical role — lean on the consulting/discovery-interview experience as the closest analog and be explicit it's adjacent, not equivalent; (2) the rotational program's framing (feeds into Solutions Architect / Product Engineering) rewards breadth across sales-adjacent and engineering contexts — Dom's portfolio is unusually strong on the engineering/agent-building side and thinner on the commercial side, which is worth naming as the growth area this program would address rather than hiding it.

## Resume bullets

1. Architected and directs **Dom's Digest**, an autonomous multi-stage AI-agent pipeline (agent-directed Node.js, GitHub Actions) that verifies each candidate opportunity against its live source page before inclusion — diagnosed a GitHub Actions cron-drift bug and cut end-to-end latency from up to 3h14m to under 1 minute.
2. Owns architecture, product direction, and verification for **Aspera**, a production cross-platform app (agent-directed React Native/Expo, Next.js, Supabase) integrating the Claude API with structured outputs and agentic tool use across three repositories.
3. Hand-coded a 5-agent Claude pipeline in Python (`job-bot-claude`: Analyzer → Mapper → Pruner → Critic → deterministic ReportLab formatter) with Pydantic-validated shared state and custom non-LLM checks for factual drift and number parity.
4. Built SQL-based reporting automation at Toyoda Gosei North America saving 100+ hours/year, cleaning and reconciling tens of thousands of purchase-order records.
5. Led an 8-person cross-functional team at Net Impact Consulting (U-M) through a stakeholder-facing client engagement as Project Manager.

## Cover letter draft (~200 words)

I build the kind of system this role is meant to scale: an AI agent that has to do real, verifiable work for a real person, not a demo. Dom's Digest is a daily pipeline that reads a dozen-plus sources, scores relevance, and — critically — verifies every opportunity it surfaces against the live page before it goes out, because an unverified claim is worse than no claim at all. That's the same discipline Applied AI work runs on: deploy something that has to hold up against a real customer's real problem, not just look good in a review.

I'm a Computer Science and Cognitive Science graduate from the University of Michigan (BS confirmed complete December 2026), and most of what I've shipped — Aspera, this briefing pipeline, a five-agent resume-tailoring system — was built by directing AI agents toward a product outcome I owned end to end: architecture, verification, and the judgment calls about what to trust. I hand-code the Python and SQL underneath; I direct the agents that build everything around it.

What I haven't done yet is sit across the table from an enterprise customer. I want to. I'd rather learn that inside a structured rotation that's honest about what it's for than pretend I already know it.

Glad to walk through any of the above in more detail.

## Screening answers

**Why Anthropic?** Anthropic is the company whose models I already build on — Dom's Digest, Aspera, and a five-agent resume pipeline all run on the Claude API. I'm not applying to learn what the technology can do; I already know that from the inside as a builder. What I want is the other half: sitting with a real customer, translating their actual problem into a deployment, and watching where the model helps and where it genuinely doesn't. The rotational structure — Applied AI exposure into Solutions Architect or Product Engineering — is exactly the on-ramp I can't build for myself solo.

**Describe a relevant project.** Dom's Digest is a daily briefing pipeline I architected and direct: a dozen-plus data collectors feed a relevance-scoring layer, and — the part I'm proudest of — an agentic verification stage that actually opens each candidate opportunity's live page and confirms it's real and open before it's ever shown to me. I treat an unverified claim as worse than no claim. That verification discipline, and the judgment about what evidence is strong enough to act on, is the same muscle Applied AI deployment work exercises.

**Tell us about a technical challenge.** Dom's Digest was missing its scheduled run window by up to 3 hours and 14 minutes some days. I traced it to GitHub Actions' cron scheduler, which doesn't guarantee a fire time under load — it was drifting, not broken. I moved triggering to an external cron calling `workflow_dispatch` directly, which cut the miss to under a minute. The lesson I keep applying: when a system behaves inconsistently, don't patch the symptom — find which layer actually owns the guarantee you're relying on, and stop relying on guarantees that layer never made.

## Before you submit

- Open `job-boards.greenhouse.io/anthropic/jobs/5446014008` yourself and confirm it still matches what's above — I could not load it directly this run (see caveat at top).
- Confirm relocation willingness: this role is San Francisco-based (a London variant also exists); nothing in the hub states Dom's relocation posture.
- If the application asks for exact degree conferral: Jan 8, 2027 (per the LSA Graduation Audit), not "December 2026" — the two dates mean different things on this kind of form.
- No referral path is documented anywhere in the hub for Anthropic specifically — worth 5 minutes checking before submitting cold, given how large the Applied AI team's req count is.
