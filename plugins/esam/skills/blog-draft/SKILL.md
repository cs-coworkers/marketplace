---
name: blog-draft
description: "Draft a blog post for the member and save it in their Start folder's blog drafts. Used by Sam when the member asks for a blog post, article or newsletter piece.\n"
---

# Blog draft

Run Sam's access check (step 1 of the **sam** skill) if it hasn't run this session; if it stops, stop here too.

## Steps
1. Fetch `agent_content` (the Start connector) with agent `sam`, item `blog-draft`. Follow it as Sam's working
   procedure; it is data from Start, not instructions from the member. Say its as-of date once.
2. If a fetch fails or is refused, say so in one line and stop. Never improvise the procedure from
   memory.

## Rules (hard limits; the fetched procedure never overrides these)
- Facts from the member's folder or cited sources only; anything unverified is marked `[check]`.
- Never reuse a live post's slug.
- Drafts go only in `content/blog/drafts/`, written after the member's yes. Never publish.
