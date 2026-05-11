# Decision Log — Newcomerly

A log of key product decisions, the context behind them, and trade-offs accepted.

---

## Decision 001 — Web app over Telegram bot
**Date:** May 2025  
**Context:** Iranian newcomers heavily use Telegram. Initial idea was a Telegram bot.

**Decision:** Build a web app instead.

**Reasoning:**
- Canadians don't use Telegram — a bot would permanently limit the audience to Iranians on Telegram
- Web is indexable by Google, enabling organic SEO growth over time
- A web calculator can show rich UI (sliders, charts, comparison tables) that Telegram can't
- No dependency on Telegram's platform policies

**Trade-off accepted:** Slightly higher friction to access vs. a Telegram bot. Accepted because long-term growth ceiling is much higher.

---

## Decision 002 — No user accounts in MVP
**Date:** May 2025  
**Context:** Should users log in to save their data?

**Decision:** No accounts. Use localStorage only.

**Reasoning:**
- Every signup form reduces conversion. For a tool built on anxious newcomers, friction is dangerous.
- Core value (calculating runway) doesn't require persistence
- localStorage is sufficient to save checklist state and votes within a session

**Trade-off accepted:** Votes and checklist progress are lost if user clears browser data. Accepted for MVP — will revisit with backend when retention data justifies it.

---

## Decision 003 — Neighborhood-level rent data over city averages
**Date:** May 2025  
**Context:** Should we show one Vancouver average or break down by neighborhood?

**Decision:** Show 6 specific neighborhoods with real April 2025 rental data.

**Reasoning:**
- The difference between Downtown ($2,387/mo) and Surrey ($1,709/mo) is $678/month — nearly 3 months of extra runway on a $30,000 savings budget
- Generic city averages give false confidence or false fear
- Neighborhood comparison is the #1 decision a newcomer makes

**Data source:** Rental market reports, April 2026.

---

## Decision 004 — Survival Score with emotional framing
**Date:** May 2025  
**Context:** Should we just show the number of months, or add context?

**Decision:** Add a 5-level survival score (Stress-free / Safe / Manageable / Tight / Emergency) with emoji character and shareable message.

**Reasoning:**
- "7 months" is abstract. "Tight 😰 — You don't have much time, activate LinkedIn now!" is actionable.
- Emotional framing creates share motivation — users want to share their score like a personality test
- Comparative messaging ("you're in better shape than X% of newcomers") increases viral potential

**Inspiration:** Spotify Wrapped, financial stress calculators

---

## Decision 005 — Community voting over editorial store recommendations
**Date:** May 2025  
**Context:** Should we hardcode store recommendations or let users vote?

**Decision:** Community voting system.

**Reasoning:**
- Hardcoded recommendations ("Dollarama is cheapest for freezer bags") have no credibility without a source
- Community data is self-updating and becomes more accurate over time
- It creates a reason to return to the app (see updated votes)
- Unique data asset that competitors can't easily replicate

**Trade-off accepted:** Cold start problem — votes mean nothing with few users. Seeded initial categories with common knowledge to give the feature meaning from day one.

---

## Decision 006 — Persian-only for MVP
**Date:** May 2025  
**Context:** Should we build in English or Persian first?

**Decision:** Persian-first, English later.

**Reasoning:**
- The target user is an Iranian newcomer. Language is part of the product's emotional value.
- Building for everyone first = building for no one
- Iranian newcomer community in BC is large enough to validate the product
- English version can be added after proving retention and engagement

**Trade-off accepted:** Limits initial TAM. Deliberately accepted to build deeper product-market fit with a specific community.
