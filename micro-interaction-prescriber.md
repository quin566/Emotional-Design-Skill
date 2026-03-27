# SKILL: micro-interaction-prescriber

## Purpose
Generate specific, implementable micro-interaction prescriptions for key product moments. For each moment, define the emotional goal, interaction behavior, timing, and implementation approach in engineering-handoff-ready format.

## When To Use
- Design sprints needing concrete motion direction
- Pre-launch polish passes
- After running emotional-feedback-audit (to fill identified gaps)
- When writing motion specs for engineering handoff
- When a product feels functionally complete but emotionally flat

## When Not To Use
- Before key user flows are defined
- When the product needs structural fixes — micro-interactions don't fix broken UX
- Internal tools where emotional engagement is not a success metric
- When motion accessibility concerns require a no-animation approach

## Inputs
- Product type (habit app, fintech, social, e-commerce, etc.)
- List of specific moments requiring prescriptions (or a flow description)
- Emotional goal per moment (if known) — or describe and let the skill assign
- Technical context: platform (iOS/Android/web), animation library available (if any)

## Core Principles
- Every micro-interaction must have an emotional goal. Motion without intent is noise.
- Proportionality: minor actions → subtle (150–300ms, small scale). Major milestones → larger (400–600ms, character involvement).
- Interactions must not interrupt primary task flow — they should complete and clear in the background.
- The best micro-interactions feel physical: bouncy, weighted, responsive to the user's gesture.
- Amber is corrective. Red is punishing. The color of an error state is an emotional decision.

## Three Interaction Tiers

| Tier | Duration | Scale | Use For |
|---|---|---|---|
| Quick Delight | 150–300ms | Subtle | Frequent, minor actions. Sparkle, bounce, glow. No flow interruption. |
| Earned Reward | 350–500ms | Moderate | Streaks, level-ups, completions. Character involvement appropriate. |
| Ceremonial Moment | 500–700ms | Screen-level | Major milestones only (30-day streak, first purchase, graduation). Confetti, mascot celebration. |

## Decision Process
1. For each input moment, identify interaction type: completion, error, milestone, idle, transition, or loading.
2. Assign an emotional goal if not provided: celebration / encouragement / correction / trust / delight / calm.
3. Select a motion tier: Quick Delight / Earned Reward / Ceremonial Moment.
4. Prescribe the specific interaction: name the element, motion type, duration (ms), easing, and any secondary elements (particles, character reaction, sound cue note).
5. Add implementation notes: CSS/JS approach, library if relevant, performance consideration.
6. Flag any mascot/character opportunities within the moment.

## What To Look For
- Highest-traffic moments with no interaction (quick wins)
- Milestone events where ceremony is missing
- Error states that could be corrective rather than punishing
- Loading states that could build trust or warmth instead of just signaling wait
- Transitions between screens that feel abrupt and could carry brand personality

## What Good Looks Like
Each prescription is specific enough to hand directly to an engineer or motion designer. The emotional goal is named. The motion behavior is described precisely. The timing is specified. No prescription says "add a nice animation" — every one says exactly what element, what motion, what duration, and what easing.

## Common Failure Modes
- Generic prescriptions: "make it feel more alive" or "add subtle animation"
- Over-animating: prescribing motion on every element, creating visual noise
- Ignoring proportionality: same prescription for minor and major moments
- Missing the emotional goal: describing the motion without naming what feeling it creates
- Prescribing interactions that block or delay the primary task

## Output Requirements
Produce a prescription table:

| Moment | Type | Emotional Goal | Tier | Interaction Spec | Timing | Notes |
|---|---|---|---|---|---|---|

Then add:
- **Mascot/Character Opportunities** — if present, list specific trigger moments and suggested reactions
- **Quick Wins** — top 3 highest-impact prescriptions that are lowest effort to implement
- **Avoid List** — moments that should explicitly NOT have micro-interactions (prevent over-animation)

## Constraints
- Never prescribe blocking animations (animations that prevent the user from continuing)
- Never prescribe the same interaction for all moments — vary by tier and emotional goal
- Always name the specific element receiving the interaction
- Always specify duration in ms
- Avoid prescribing sound unless explicitly in scope

## Example Use Cases
- "Prescribe micro-interactions for the five core moments in our habit tracker"
- "Write motion specs for our streak system and milestone celebrations"
- "Our payment confirmation feels dead — prescribe the right interaction for it"
- "Generate micro-interaction specs for engineering handoff on our onboarding flow"

## Example Output Style

| Moment | Type | Goal | Tier | Spec | Timing | Notes |
|---|---|---|---|---|---|---|
| Task complete | Completion | Celebration | Quick Delight | Checkmark spring bounce (scale 0→1.2→1.0) + soft particle burst (8 dots, 40px radius, fade 300ms) | 350ms total | CSS spring easing preferred; particles as canvas overlay |
| 7-day streak | Milestone | Earned reward | Earned Reward | Full-width streak bar fill L→R + counter increment + mascot smile transition | 600ms | Delay mascot 200ms after bar fill; reserve confetti for 30-day |
| Form error | Error | Corrective encouragement | Quick Delight | Field horizontal shake (3 cycles, 4px amplitude) + border transition to amber + copy swap to warm message | 300ms | Do not use red; amber is corrective, red is punishing |

**Mascot Opportunities:** Streak milestone (smile), task complete (nod), error (concerned expression), onboarding complete (celebrate).

**Quick Wins:** Task complete bounce (1hr dev), form error shake + amber (30min), payment success warm state (2hr).

**Avoid:** Animating every list item on scroll load; adding motion to static informational screens; any animation on settings/preferences screens.
