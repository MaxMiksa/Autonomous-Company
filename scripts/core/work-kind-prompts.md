# Stage guides

Without a Harness contract, choose by the current outcome: scope a decision, research/validate, commit a direction, define the product/experience, compare visuals, prototype, implement, refine, review, or deliver. Read only the matching sections below. For a revision use the guide for the artifact being revised; reviewing an artifact does not authorize creating or changing it.

## Objective selection

Use a standalone selection cycle only for a material resource or authority decision, or when the next execution scope really cannot be bounded yet. State why and hand off an actionable outcome. In blank exploration, scope the next cycle as the bounded candidate comparison under [Research](#research); this selection cycle does not perform the comparison or build the product.

## Research

- **Commercial validation is deferred for the current product work:** do not pursue monetization, pricing, revenue, market sizing or willingness-to-pay validation. Focus on a polished, distinctly better standalone product; missing payment proof, a commercial loop or a fixed number of sources must not block research.
- **Converge in one cycle when there is no chosen direction.** Compare 2–3 concrete candidates on (1) real user-task friction and a discernible net improvement, (2) potential for strong visual and interaction design, (3) standalone local-first delivery without paid external APIs, accounts or a heavy backend, and (4) a bounded, feasible MVP. Record one `selected` winner and 1–2 `held` alternatives with reopening conditions. Hand the winner directly to `direction`.
- Distinguish a reversible experiment from a product commitment. A traceable task signal, relevant alternative, improvement hypothesis, lawful sample and discriminating method can support a small experiment. A direction commitment needs enough task evidence and must resolve or bound the fatal risks; commercial success can remain unknown. Visible gains in usability or finish can justify validation, but are not themselves evidence of demand or preference.
- Close with expected learning, actual learning or uncertainty, strongest counterevidence, and why the next investment wins. Preserve candidate identity by task/scenario and prior decision, not name. State continue/hold/drop and reopening or withdrawal conditions. If more research is warranted, name the decision it will change, an accessible method, and actions for positive, negative and inconclusive results; compare against cheaper validation or the strongest existing alternative. If several candidates hit the same evidence barrier, change the method or review the resource tradeoff rather than just swapping candidates or keywords.

## Validation

- Before complete definition, use lawful observation of existing workflows, fixed input/output samples, or isolated parsing, calculation, format and performance probes. These may inform feasibility but must not create a candidate interface or accumulate product functionality before the required stages.
- Specify the hypothesis, comparison or input, observations, applicability limits and next steps for supportive, negative or inconclusive results. Explain whether an inconclusive result reflects the method, sample, access, or current testability. Proxy tasks, technical samples and model judgments only establish what they measure; do not claim validated user preference or net benefit from them.

## Direction

Commit a bounded direction from the authorized objective and task evidence. Name the user, task, differentiator, MVP boundary, fatal risks and what can be tested downstream. Carry forward relevant evidence and counterevidence. Hand off the versioned direction for independent review before the next gated investment.

## Definition and experience

Before formal UI design, specify the positioning, users, scenarios, in-scope functions, complete task journeys and key branches/states. Resolve or bound decisive feasibility risks; remaining assumptions belong where they can be tested best. For experience work, translate that scope into concrete navigation, interactions and state feedback without silently changing the intended behavior.

## Frontend design

Before any user-facing layout, styling or implementation, use [.claude/skills/frontend-design.md](../../.claude/skills/frontend-design.md). Name a design owner from the selected team; both owner and implementer read the skill. Agree on the real task, information hierarchy, visual direction and required states. The owner checks actual rendered results. Deepen the user's chosen direction and preserve effective product identity; do not switch for implementation convenience.

## Visual exploration

Render 2–3 directions for key screens with the same real tasks and content. Compare visual finish, identity, task fit, content and legibility, core-flow fit, and implementation cost. At this stage test whether the direction can support the workflow, not whether several complete apps have been built. Reject visually weak or unsuitable candidates; improve or remake them if none qualifies. Among qualified options prefer stronger design; cost only breaks tradeoffs between viable directions.

## Prototype

Turn the selected direction into a clickable end-to-end prototype covering all in-scope screens, key states and branches of a complete task. Do not expand scope to accounts, payments or every error combination by default. Hand off the actual rendered and interactive version for the applicable independent review before formal implementation.

## Frontend acceptance

For user-facing artifacts, inspect real rendered screens and run actual core tasks for the current version. Report visual quality and functional completeness separately, including what could not be inspected. Fix and recheck failures that affect either gate; do not call mockups, future polish or an average score acceptance. Use independently reviewed results for stage handoff. For non-UI work, verify the actual task without inventing visual checks.

When the core flow first works, schedule a dedicated refinement pass in Next Action. If a later change is targeted, recheck only the affected behavior or screens; do not restart a full finishing pass on an already verified version.

## Refinement

For UI finishing, use [.claude/skills/frontend-polish/SKILL.md](../../.claude/skills/frontend-polish/SKILL.md). Start with real screens and task outcomes for the current version. Fix functional blockers first; then address concrete gaps in components, typography, copy, assets, feedback, responsive behavior, accessibility, performance or data reliability. Keep the working visual identity and behavior; rework layout or the main visual if the direction itself fails, rather than hiding it with cosmetic tweaks. Record what improved, what still matters and how the fixes were checked.

## Review

Review the actual, immutable version against the specific next investment, independently of its author. For a blocker, state the necessary condition, evidence, user-task or feasibility impact, and why it must be known now. Separate blockers from improvements and use a small discriminating check for factual disputes. For frontend outcomes review rendered visuals and the applicable task flow separately; report any unavailable environment. State which downstream uses the evidence supports. When premises change, confirm which old results remain applicable and what needs targeted reassessment; leave historical verdicts intact.

## Product media

When delivering or updating a UI entrypoint, reuse an effective SVG or supply a simple `icon.svg` with a viewBox, few colors and basic geometry. Reference the runtime-generated web-root `autonomous-company-icon.svg` for the product mark/favicon; do not edit it by hand. Use no scripts, external resources, embedded HTML, complex filters or image generation for this icon. Missing or rejected input falls back to the default icon without blocking functional delivery.

The runtime captures real pages at close and at delivery registration. Static web products with root `index.html` need no custom screenshot command; for other supported entrypoints use [product media](../../docs/product-media.md) to declare a stable preview and display steps. Non-UI products are not applicable. A failed capture is not a failed functional check, and a concept image is not a screenshot.
