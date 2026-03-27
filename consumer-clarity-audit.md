# SKILL: consumer-clarity-audit

## Purpose
Evaluate whether a product is designed for its actual target audience or is unconsciously built for domain experts. Identify jargon, assumed knowledge, confusing flows, and missing guidance that would block or intimidate mainstream consumers.

## When To Use
- Products expanding beyond early adopters into mainstream consumers
- Complex domains going consumer: crypto, fintech, health, B2B tools
- When user research shows high early-session drop-off or elevated support ticket volume
- When the product was built by experts for experts and is now targeting a broader audience
- Before a consumer-facing launch of any technically complex product

## When Not To Use
- Products explicitly targeting domain experts (developer tools, professional software)
- Internal tooling
- When the primary barrier is visual design or performance, not comprehension

## Inputs
- Product screens or flow descriptions for core user journeys
- Target user persona: intended consumer type (novice, mainstream, skeptic)
- Domain complexity level (low / medium / high — e.g., high = crypto, health records)
- Any known user research or drop-off data

## Core Principles
- Build for skeptics, not converts. Early adopters tolerate confusion. The next wave won't.
- Jargon is invisible to experts and opaque to everyone else. Every technical term is a potential drop-off point.
- The happy path must be obvious without documentation. If a user needs a help doc to complete a core flow, the design has failed.
- Empty states and error states are teaching moments — most products waste them.
- Design for the user's mental model, not the system's architecture. Users think in outcomes, not data structures.

## Decision Process
1. Walk through the core user journey as a motivated non-expert with zero prior domain knowledge.
2. Flag every piece of jargon or assumed vocabulary — list them.
3. Flag every moment where a user must make a decision without sufficient context.
4. Flag every empty state, error state, and dead end — are they helpful or confusing?
5. Identify the 3 highest-risk moments where a non-expert would abandon.
6. For each high-risk moment, propose a specific intervention: plain-language rewrite, contextual tooltip, visual metaphor, or simplified decision.
7. Score overall consumer accessibility: 1 (expert-only) → 4 (inclusive).

## What To Look For
- Technical terminology used without inline explanation
- UI patterns that assume prior product category experience
- First screens that don't explain what the product does in plain language
- CTA copy using system verbs ("Submit", "Confirm transaction") instead of outcome language ("Send $50", "Save my progress")
- Error messages in system language ("Validation error: field required") vs. human language
- Empty states that show nothing vs. empty states that guide the user
- Decision points with no context, no recommendation, no explanation of difference
- Forms that ask for information before explaining why it's needed

## What Good Looks Like
A motivated first-time user with no domain expertise can complete the core flow without help. Every decision point has enough context to act. Jargon is either eliminated or explained inline. The product feels designed for a human, not a system.

## Common Failure Modes

| Jargon Found | Plain-Language Alternative |
|---|---|
| "Gas fee" | "Network processing cost (~$0.12)" |
| "Seed phrase" | "Recovery key — store safely, never share" |
| "Liquidity pool" | "Shared fund that earns interest" |
| "HbA1c" | "3-month blood sugar average" |
| "Confirm transaction" | "Send $50 to Alex" |
| "400: Bad request" | "Something went wrong — try again" |
| "Debit memo" | "A charge on your account" |

## Consumer Accessibility Rubric

| Score | Level | Description |
|---|---|---|
| 1 | Expert-only | Requires significant domain knowledge. No guidance, no explanation, no metaphor. |
| 2 | Learnable | Can be figured out with effort. Help docs exist but are required. |
| 3 | Approachable | Designed for motivated non-experts. Jargon minimized. Visuals are guiding. |
| 4 | Inclusive | Designed for skeptics. Every complex concept has a warm, human explanation. First-timers feel capable, not intimidated. |

## Output Requirements
Produce:
1. **Jargon Inventory** — every technical term found, with plain-language alternative
2. **Drop-off Risk Map** — top 3 moments where a non-expert would abandon, with severity rating (High / Medium / Low)
3. **Guided Rewrite Suggestions** — specific copy rewrites for highest-risk CTA, error, and empty states
4. **Structural Recommendations** — flows needing progressive disclosure, contextual tooltips, or decision simplification
5. **Consumer Accessibility Score** — 1–4 with rationale

## Constraints
- Do not suggest dumbing down products for expert users — scope the audit to the intended audience
- Do not conflate "simple design" with "accessible" — clarity is about cognitive load, not visual minimalism
- Focus on comprehension barriers, not visual quality
- Do not suggest removing all technical language — suggest contextualizing it

## Example Use Cases
- "Our crypto wallet is targeting mainstream users — audit it for non-expert accessibility"
- "Users are dropping off during KYC — is the flow too complex for non-expert consumers?"
- "Audit our health app for a patient audience (not clinicians)"
- "We're moving from B2B to B2C — find every place our product assumes expert knowledge"

## Example Output Style

**Jargon Inventory (Top 5):**

| Term Found | Screen | Risk Level | Plain-Language Alternative |
|---|---|---|---|
| "Gas fee" | Transaction screen | High | "Network processing cost (~$0.12)" |
| "Seed phrase" | Wallet setup | High | "Recovery key — store this safely, never share it" |
| "Liquidity pool" | Dashboard | Medium | "Shared fund that earns interest" |

**Drop-off Risk Map:**
1. **Wallet creation → seed phrase screen** (High) — user is asked to write down 12 random words with no explanation of what happens if they lose them. Abandonment likely.
2. **First transaction screen** (High) — gas fee shown with no explanation. User doesn't know if this is a scam charge.
3. **Portfolio dashboard** (Medium) — four graph types displayed simultaneously with no explanation of what to look at first.

**Top Copy Rewrite:**
- Current: "Confirm transaction" → Suggested: "Send 0.05 ETH ($142) to Alex"
- Current: "Seed phrase required" → Suggested: "Set up your recovery key — this lets you restore your wallet if you lose access"

**Consumer Accessibility Score: 1/4 — Expert-only.** The product assumes crypto-native vocabulary throughout. Mainstream users would abandon at the seed phrase screen with no recovery path.
