# Product Thinking — Newcomerly

## Discovery & Problem Validation

### How I found the problem
I discovered this problem by living it.

As a newly arrived Iranian immigrant in Vancouver, I was spending significant mental energy trying to answer: *"How long can we survive on our savings?"*

Existing tools (generic budget apps, English-only calculators) didn't account for:
- Persian-speaking users unfamiliar with Canadian cost structure
- Vancouver-specific costs (daycare subsidies, neighborhood rent differences)
- The emotional context of financial anxiety during immigration

### User Research
Primary research method: personal experience + community observation

**Target Persona — "Aida"**
- Iranian professional, recently immigrated to BC
- Family of 3-4, one child under 5
- $20,000–$50,000 CAD in savings
- No Canadian work history
- Primary anxiety: financial runway before finding employment
- Behavior: active in Iranian Facebook groups and Telegram channels

---

## MVP Decisions

### What I built
A single-page web app with three core features:
1. Cost calculator with Vancouver neighborhood data
2. Community store comparison (voting system)
3. Pre-arrival checklist

### What I intentionally left out of MVP
| Feature | Reason for exclusion |
|---|---|
| User accounts / login | Adds friction, not needed for core value |
| Backend database | localStorage sufficient for MVP validation |
| English version | Focus on Iranian newcomers first, validate before expanding |
| Calgary / Toronto | Validate Vancouver before scaling geographically |
| Native app | Web-first for faster iteration and zero install barrier |

### Why web, not Telegram bot
Iranian community in Vancouver uses Telegram — but:
- Canadians don't, limiting growth ceiling
- Web is indexable by Google (SEO potential)
- Richer UI possible for calculator interactions
- No platform dependency risk

---

## Key Product Decisions

### 1. Persian-first
**Decision:** Build entirely in Persian (Farsi) with RTL layout

**Rationale:** The anxiety of financial planning is high enough without adding language friction. A Persian-speaking user should feel this was built *for them*, not adapted for them.

**Trade-off:** Limits initial audience to Persian speakers. Accepted this trade-off to build deeper value for a specific niche before expanding.

---

### 2. Neighborhood-level data, not city-wide averages
**Decision:** Show costs for 6 specific Vancouver neighborhoods (Downtown, Burnaby, Surrey, etc.)

**Rationale:** A $700/month rent difference between Downtown and Surrey is a life-changing decision for a newcomer. City-wide averages hide this.

**Impact:** Nudge system recommends cheaper neighborhoods with transit access — actionable advice, not just data.

---

### 3. Survival Score (Safe / Tight / Dangerous)
**Decision:** Add emotional score label to runway number

**Rationale:** "6 months" means nothing in isolation. "Dangerous 😱" combined with a specific message creates urgency and shareability.

**Viral mechanic:** The share card with score + character makes results worth sharing in WhatsApp groups and Telegram channels.

---

### 4. Community voting for store comparison
**Decision:** Let users vote on cheapest stores per product category

**Rationale:** No reliable Persian-language source existed for "where do Iranian immigrants actually shop in Vancouver." Community data is more trusted than editorial data.

**Long-term moat:** As votes accumulate, the data becomes a unique asset that can't be replicated by a competitor without the community.

---

## Metrics I'm Tracking

| Metric | Why it matters |
|---|---|
| Calculator completions | Core engagement — did user finish the flow? |
| Share card opens | Viral potential indicator |
| Store votes cast | Community engagement depth |
| Checklist items ticked | Session depth, return visits |
| Neighborhood distribution | Understanding where users live |

---

## What I'd Do With 6 Months and a Team

**Month 1–2:** Validate retention. Are users coming back?

**Month 3:** Add real backend for shared community data. Votes become meaningful when they're persistent across users.

**Month 4:** English version. Same product, broader audience.

**Month 5:** Affiliate partnerships. Wise, Remitly, Neo Financial all have newcomer programs.

**Month 6:** Expand to Calgary and Toronto with local cost data.
