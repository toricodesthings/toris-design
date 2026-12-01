---
name: tori-review
description: >-
  In-depth, scored Tori Design review of any UI target: a screen, component, page, diff, PR, live URL, screenshot or design file. Walks every Tori Design dimension (direction, Gestalt perception, spacing, surfaces and color, icons, copy, typography, shell and layout, focal moments, motion, accessibility, behavioral laws) against the rendered result, verifies each finding in code, scores 0–10 per dimension and returns ranked Before | After | Rule / Why fixes. Use when asked to review, audit, critique, grade or check UI/UX, design quality, slop, polish or perception, or "/tori-review <target>". Reports only; edits nothing unless asked.
---

# Tori Review

A full design review through the **Tori Design** system. Load the `tori-design` skill first: its `SKILL.md`, then each reference named below as its dimension comes up. Never review from memory of the rules.

Project rules beat this skill: if the repo has a manifesto, `AGENTS.md` or design docs, read them first and judge against them too. Where they conflict with Tori, the project wins; say so in the finding.

## 1. Scope the Target

- **Explicit target** (path, component, route, URL, PR number, screenshot): review that.
- **No target:** review the UI touched by the current diff (`git diff` + untracked UI files). Nothing changed → ask what to review.
- List every state the target has (empty, loading, error, stale, hover, focus, pressed, open, reduced motion, light and dark, touch, narrow, RTL if localized). A review that skips a state says so.

## 2. See It First

Judge what humans see, not the source. Render each state before scoring:

- Local app: run the project's preview/dev command and capture it with Playwright (screenshot each state; hover/focus/press via the browser tools).
- URL or standalone HTML: `node <tori-design>/scripts/snapshot.mjs <url> review/original.html`.
- If nothing can render, review the code and mark every visual score **unverified**.

Then read the code behind each region so every finding cites `file:line`.

## 3. Walk the Dimensions

Score each **0–10**. Every point lost must map to a finding.

| # | Dimension | Reference | Ask |
| --- | --- | --- | --- |
| 1 | **Direction & identity** | `philosophy-and-laws.md` | Can you write the 5-line Direction from the screen? Does the template swap test fail (good)? One signature, not five? |
| 2 | **Gestalt perception** | `tokens-surfaces-and-materials.md` §5 | Cover the labels: can you still tell what belongs together? Does each group have one cue set (proximity, similarity, region) that agrees? One focal point? Any box-in-box, false kinship, closure cue with nothing behind it, or one unit's parts moving apart? |
| 3 | **Spacing & alignment** | `tokens-surfaces-and-materials.md` §5 | `4px` scale, equal role = equal size, inner gap < outer gap, icon/label/number columns on one axis? |
| 4 | **Surfaces, light & color** | `tokens-surfaces-and-materials.md` §1–4, §6–7 | Surface ladder, catchlights, one scarce accent, three ink roles, concentric squircle radii, no nested blur, named layers? |
| 5 | **Icons** | `typography-and-copy.md`, `signs-and-redlines.md` §3 | One stroke family, fixed box, ink-role color, zero emoji? |
| 6 | **Copy & data** | `typography-and-copy.md`, `signs-and-redlines.md` §5 | Plain domain nouns, each fact once, no `!`/trailing periods/hype, anchored deltas, plausible consistent data? |
| 7 | **Typography** | `typography-and-copy.md` | Outfit + Sora roles, weights in range, `tabular-nums`, sentence case, no small negative tracking or UI italics? |
| 8 | **Shell & layout** | `apple-shell-and-mobile.md`, `page-flows-and-archetypes.md` | Right archetype, width tier and `ShellMode` recomposition; island states; zero-CLS skeletons? |
| 9 | **Focal moments & visuals** | `visuals-effects-and-refs.md` | 1–2 earned moments, one hero chart, quiet chrome around them, feathered edges? |
| 10 | **Motion** | `motion-and-physics.md` | Passes the frequency gate, springs not timelines, compositor-only, interruptible, common fate, paused when idle, reduced motion honored? |
| 11 | **Accessibility** | `primitives-and-enforcement.md` §2 | Contrast over every ground, `:focus-visible`, names and roles, `44px` touch floor, keyboard path, color/motion never carry meaning alone? |
| 12 | **Behavior & laws** | `SKILL.md` §2, `philosophy-and-laws.md` | Instant comprehension, progressive discovery, visible trust (live/stale/offline), intact identity, calm before power, reversible and neutral failure? |

Skip a dimension only when the target has nothing for it (a copy-only change has no motion); mark it **n/a**, not 10.

### Scoring Scale

- **9–10:** Deliberate everywhere; visual relationships match meaning exactly. Nothing to change but taste.
- **7–8:** Sound; minor drift in secondary areas.
- **5–6:** Works in parts; some elements read as disconnected, mis-grouped or off-system.
- **3–4:** The user has to read labels or guess to understand structure, state or action.
- **0–2:** No system: scattered, inconsistent or misleading.

## 4. Verify Every Finding

Before reporting, confirm each finding in the render **and** the code. Drop anything you can't point to. Rank by user impact:

- **Blocker:** breaks a law, accessibility, trust or data integrity; or misleads.
- **Major:** a visible system violation a user would feel (wrong grouping, off-system surface, competing focal points).
- **Minor:** polish (a `2px` drift, one off-tone ink).

Triage the whole target as in `tori-design` §1: *Heavy*, *Light polish* or *Already strong*. Already strong → say so and give at most 2–3 micro-refinements. Never invent problems to fill the table.

## 5. Report

1. **Verdict:** triage class, overall score (mean of scored dimensions, one decimal) and one sentence on the biggest lever.
2. **Scorecard:** `Dimension | Score | Why` (one line each; mark unverified and n/a).
3. **Findings:** one `Severity | Where | Before | After | Rule / Why` table, ranked, each with `file:line` and the exact fix (token, value, primitive).
4. **Top 3:** the three changes that raise the score most, in order.
5. **Not checked:** states, viewports or themes you couldn't render.

Do not edit files. Offer to apply the fixes; if the user agrees, apply them in the `tori-design` pass order.

---

*Gestalt scoring adapted from the `gestalt-ui` skill by wondelai, MIT.*
