# SKILL: emotional-feedback-audit

## Purpose
Audit a product's key interaction moments — confirmations, errors, milestones, idle states — to identify where emotional resonance is missing and prescribe specific upgrades that make the product feel alive and rewarding to use.

## When To Use
- Habit-forming or repeat-use products (journaling, fitness, language learning, task management)
- Pre-launch polish passes on any consumer product
- Engagement or retention improvement projects
- When user research shows low "delight" or high churn after initial use
- Any product where return visits are a success metric

## When Not To Use
- Pure developer tools or internal dashboards where emotional tone is irrelevant
- Early wireframe or architecture stages (wait for key flows to be defined)
- When the product's primary complaint is about functionality, not feel

## Inputs
- Screen designs or flow descriptions for the key user journeys
- A list of the product's highest-frequency user actions
- Product type and target user (consumer, prosumer, expert)
- Any mascot or character assets if present

## Core Principles
- Confirmation is the highest-frequency emotional moment in any product. A dead confirmation trains users that the product doesn't care.
- Emotional feedback must map to a specific goal: celebration, encouragement, correction, trust, or delight. Motion without intent is noise.
- Responses must be proportional: minor actions → subtle response; major milestones → larger celebration.
- Character/mascot reactions are emotional proxies. Users mirror the emotions they see.
- Emotional feedback loops drive return behavior — this is product strategy, not decoration.

## Decision Process
1. Map every key user action in the flow (complete task, make error, hit milestone, idle, onboard).
2. For each moment, ask: does the UI respond emotionally or just confirm state?
3. Score each moment: Dead (0) / Functional (1) / Alive (2) / Premium (3).
4. Identify the top 3–5 highest-traffic moments with the lowest emotional score.
5. For each, assign an emotional goal (celebration, encouragement, correction, trust).
6. Prescribe a specific micro-interaction or motion upgrade.
7. Flag any mascot/character assets being underused as emotional proxies.

## What To Look For
- Static checkmarks or color-only confirmation states
- Error messages that feel clinical or punishing rather than corrective
- Milestone events (streaks, level-ups, completions) with no ceremony
- Characters or mascots that never react to user actions
- Idle states with no animation or warmth
- Progress indicators that show data but create no sense of momentum
- Success states identical in weight to neutral states

## What Good Looks Like
Every high-frequency action has an intentional emotional response. Confirmations feel rewarding. Errors feel corrective, not punishing. Milestones feel earned. Characters react. The product feels like it notices the user.

## Common Failure Modes
- Green checkmark as the entire success state
- "Your task is complete." as the only copy — no warmth, no personality
- Same confetti animation for completing one task and hitting a 100-day streak (no proportionality)
- Mascot appears in marketing but never reacts in-product
- Loading states with no character — neutral spinner, no warmth
- Error states with system language ("Error 404") rather than human language

## Output Requirements
Produce a structured audit with:
1. **Emotional Dead Zones** — a prioritized list of moments with no or low emotional response, ranked by user traffic/impact
2. **Upgrade Prescriptions** — for each dead zone: emotional goal + specific suggested interaction (e.g., "subtle bounce + sparkle on task complete")
3. **Mascot Opportunity List** — if characters are present, list 3–5 emotional states to trigger and when
4. **Quick Wins** — 3 highest-impact changes that require minimal implementation effort
5. **Overall Emotional Resonance Score** — 1–4 scale rating across: confirmation states, error states, milestone states, idle states

## Constraints
- Do not suggest animations that interrupt primary task flow
- Do not recommend the same interaction for all moments — proportionality matters
- Do not assume high visual polish substitutes for emotional responsiveness — they are separate
- Avoid generic suggestions like "add more animations" — every suggestion must name the moment, the emotional goal, and the specific interaction

## Example Use Cases
- "Audit the task completion flow in this habit tracker app"
- "What emotional moments is this onboarding flow missing?"
- "Our retention drops after day 7 — find emotional design gaps in the core loop"
- "Review how our mascot is being used and how we could activate it more"
- "We're launching next month — run an emotional feedback audit on the five core user flows"

## Example Output Style

**Emotional Dead Zones (Top 3):**

| Moment | Current State | Score | Emotional Goal |
|---|---|---|---|
| Task complete | Static green checkmark | Dead (0) | Celebration |
| 7-day streak reached | Text banner only | Functional (1) | Earned reward |
| Form error | Red border + "Invalid input" | Functional (1) | Corrective encouragement |

**Upgrade Prescriptions:**
- **Task complete:** Add a subtle bounce to the checkmark + a soft particle burst. Duration: 400ms. Goal: make completion feel satisfying every time.
- **7-day streak:** Trigger mascot smile animation + confetti scaled to streak length. Reserve large celebration for major milestones.
- **Form error:** Replace "Invalid input" with "Almost — just check your email format." Warm the red to amber. Add a gentle shake to the field.

**Overall Score:** Confirmation states: 1/4 | Error states: 1/4 | Milestone states: 1/4 | Idle states: 0/4
