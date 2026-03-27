# SKILL: polish-trust-calibrator

## Purpose
Evaluate whether a product's visual polish is calibrated to the trust requirements of its domain. Identifies the gap between marketing-level polish and functional-screen polish, and prioritizes interventions in high-stakes flows like payments, security, onboarding, and data submission.

## When To Use
- Products in high-trust domains: fintech, crypto, health, insurance, legal
- Any product where users must share sensitive data or complete financial transactions
- When there's a suspected mismatch between brand presentation and in-app experience
- Pre-launch reviews of transactional flows
- When conversion or completion rates on key flows are underperforming

## When Not To Use
- Pure consumer entertainment products where trust is not a primary purchase driver
- Internal tools or developer-facing products
- Early wireframe stages before visual design has been applied

## Inputs
- Screen designs for key transactional flows (payment, sign-up, confirmation, security settings)
- Product domain (fintech, health, crypto, etc.)
- Target user description (consumer vs. professional)
- Brand tier intent (mass market, premium, luxury)

## Core Principles
- Users unconsciously calibrate trust to visual quality. A rough UI in a payment flow signals incompetence.
- The trust gap is most damaging when it appears exactly where trust is most needed — in transactional and security moments.
- Micro-interactions in high-stakes flows are trust signals, not decoration. Smooth transitions on a payment confirmation communicate institutional competence.
- Visual consistency across all states (loading, empty, error, success) is a prerequisite for trust.
- The brand's claimed tier must be honored throughout — not just on the homepage.

## Decision Process
1. Identify the product's claimed brand tier (mass, premium, luxury).
2. Identify the 3–5 highest-stakes flows in the product.
3. For each flow, evaluate: transition smoothness, typography credibility, state completeness (all states resolved?), motion quality.
4. Compare polish level of each flow to: (a) marketing/homepage quality and (b) category leader quality.
5. Score each flow on the Trust-Polish rubric (1–4).
6. Identify the worst-scoring flow with the highest user impact.
7. Generate ranked intervention list targeting trust gaps, not aesthetic preferences.

## What To Look For
- Polished marketing screens paired with generic/sterile confirmation or payment screens
- Abrupt, unanimated state transitions in security or payment flows
- Generic fonts in trust-critical contexts (system fonts, unbranded defaults)
- Unresolved edge states — loading, empty, error states that look broken or unfinished
- Copy in legal/system language rather than human language in sensitive flows
- Inconsistent spacing or component quality between onboarding and core product screens

## What Good Looks Like
Every transactional flow has the same level of care as the product's best-looking screen. Transitions are smooth. Typography is intentional. Edge states are resolved. The product feels equally polished whether the user is browsing or paying.

## Common Failure Modes
- Beautiful landing page → generic Stripe checkout with no branding
- Onboarding uses rich animation → settings and security screens are static and cold
- High-res mockup quality → rough real-interaction quality on device
- Payment success screen is a plain "Transaction Complete" text with no ceremony
- Error states look like placeholder designs

## Output Requirements
Produce:
1. **Trust-Polish Scores** — score each key flow on a 1–4 rubric across: transition smoothness, typography, state completeness, motion quality
2. **Trust Gap Analysis** — identify the highest-stakes gap between brand intent and actual experience
3. **Intervention Priority List** — ranked by: (stakes of the flow) × (severity of the polish gap)
4. **"Would a user feel confident entering their card here?" Assessment** — 1–10 score with specific rationale
5. **Quick Wins** — 3 highest-impact polish upgrades that don't require design system changes

## Constraints
- Focus only on trust signals, not general aesthetic improvement
- Do not suggest cosmetic changes in low-stakes flows when high-stakes flows are unresolved
- Do not confuse "minimal design" with "unpolished" — deliberate minimalism can be high trust
- Distinguish between "functionally complete" and "trust-calibrated" — a screen can work without building confidence

## Example Use Cases
- "Review our crypto wallet's transaction confirmation flow for trust signals"
- "We're in fintech — does our product feel trustworthy enough for a mainstream user?"
- "Our sign-up completion rate is low — audit the flow for trust gaps"
- "Does our health app feel credible enough for medical professionals?"

## Example Output Style

**Trust-Polish Scores:**

| Flow | Transition | Typography | State Completeness | Motion | Score |
|---|---|---|---|---|---|
| Payment confirmation | 1/4 | 2/4 | 2/4 | 1/4 | 6/16 |
| Security settings | 2/4 | 2/4 | 3/4 | 1/4 | 8/16 |
| Onboarding | 3/4 | 3/4 | 3/4 | 3/4 | 12/16 |

**Trust Gap:** Onboarding communicates premium (12/16) but payment confirmation (6/16) is the moment highest-stakes decisions are made. This is the critical gap.

**Top Intervention:** Add a smooth animated confirmation state to the payment success screen. Replace "Transaction Complete" with a warm, branded success moment. Estimated trust impact: high.

**Confidence Score:** 4/10 — users would hesitate before entering card details given current confirmation flow quality.
