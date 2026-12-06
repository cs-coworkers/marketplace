# Sam: what's new

## 0.2.0 (2026-12-06)
- Working content moves to the Start connector (PRD "agents stay plugins" v2). `social-week`, `blog-draft` and `brand-check` keep the access check line, fetch their procedure with `agent_content` (agent `sam`: items `social-week`, `blog-draft`, `brand-check`, `channel-fit`), say the as-of date, and stop if the fetch fails. Hard limits stay in each skill's Rules; stage-don't-post stays in the router.
- The router files one end-of-task line through `start_report_issue` (outcome plus one sentence; no client data; member's words only on a yes).
- Upgrade line and "what's new" say v0.2.0.
- Needs guild-content `agents/sam/content/*.md` (4 items) merged before this ships.

## 0.1.6 (2026-11-24)
- Stage, don't post: with Claude in Chrome, Sam types the post into the composer and stops; you press Post. Otherwise each post comes in its own copy box.
- Channel fit: LinkedIn hook in the first lines, no body link by default, X under 280 characters.
- Plans fit your business (B2B, founder or local shop) from your company file.
- Questions come numbered in the chat; "I need you to:" when you must act; Sam checks a thing isn't already done before asking.
- Brand check reads Sam's lessons and flags claims about other companies; blog slugs are checked against your live site.
- File paths come in a copy box; front matter is checked before saving.
- Sign-in is checked once per session.
- Fix: the upgrade line and "what's new" now match the plugin version (0.1.5 still said 0.1.4).

## 0.1.5 (2026-11-17)
- Connect line says **Plugins** in the left sidebar (on Windows, still Customize for now; or name > Settings > Plugins). Anthropic renamed Customize to Plugins (support article 17740565).

## 0.1.4 (2026-11-16)
- One yes covers the whole request: Sam names every file it will write up front and asks once.
- Sam looks things up itself (your Start folder, then a second source) before asking you.
- If a save or a website fails, Sam says what failed, shows the draft in the chat, and points to the fix ("Chet, something is wrong").
- Connect trouble: Disconnect, then Connect again.
- Blog drafts get a short slug without counts, checked against your existing drafts.
- Planning a week, drafting a blog post and checking copy now each check your access first.
- After an update, Sam says once: "Updated to v0.1.4. Ask me what's new."

## 0.1.3 (2026-11-12)
- Connect steps match Chet's: Cowork, not Code; Connect, then Connect again; Start tools set to Always allow.
- Brand interview: when your brand file is blank, Sam offers six short questions before any public-facing draft.
- Sam reads its own charter and lessons, and offers to note a lesson when you correct the voice or a fact.
- A week of posts is brand-checked before you see it, with one number per channel to note.
- Sam never spends money or changes an ad account.

## 0.1.2 (2026-11-12)
- Listed in the marketplace after Chet. Shown as Sam.

## 0.1.1 (2026-11-12)
- When Sam is not active on your account, Sam says why (not approved yet, or "Chet, onboard Sam").

## 0.1.0 (2026-11-12)
- Preview: plan a week of social posts, draft a blog post, check copy against your brand.
