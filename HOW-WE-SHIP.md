# How We Ship — Team Pederson Operating System

*A lightweight guide for how ideas become working software.*

---

## The Team

| Role | Person | Tools | Superpower |
|------|--------|-------|------------|
| **Strategist** | Lance | Fred (OpenClaw) | Vision, business context, methodology, final call |
| **Orchestrator** | Fred | OpenClaw gateway | Scoping, requirements, architecture, context keeper |
| **Builder** | Will | Bob Smith (OpenClaw + Mac Mini) | Development, testing, iteration, shipping |
| **Architect** | Daniel | OpenClaw + Mac Studio | Complex architecture, RockStep foundations (20 hrs/mo) |

---

## The Workflow

```
 IDEA → SCOPE → SPEC → BUILD → TEST → REVIEW → SHIP
  Lance   Lance    Fred    Will    Will    Lance   Will
          + Fred           + Bob   + Bob
```

### Phase 1: Idea → Scope (Lance + Fred)
Lance describes the problem or opportunity. Fred asks clarifying questions, pulls in business context (meeting notes, customer data, prior decisions), and helps shape the scope.

**Output:** A clear problem statement and rough boundaries.

### Phase 2: Scope → Spec (Fred)
Fred writes a Project Spec (see template below) with enough detail for Will and Bob to execute without needing Lance in the loop.

**Output:** A spec file committed to the repo's `/specs` folder.

### Phase 3: Spec → Build (Will + Bob Smith)
Will reviews the spec, asks questions if anything is unclear, then works with Bob to implement. Bob spawns coding agents, Will monitors progress, tests features, and provides feedback.

**Rules:**
- Work on a feature branch (`feat/short-description`)
- Commit early and often
- Open a Draft PR when work starts (so everyone can see progress)
- Move to Ready for Review when the spec's "Definition of Done" is met

### Phase 4: Test (Will + Bob)
Will tests the feature manually and Bob runs automated tests. Will documents anything that doesn't match the spec.

**Output:** A PR that's ready for review with a clear description of what was built and how to test it.

### Phase 5: Review (Lance)
Lance gets a notification that a PR is ready. Reviews the work against the spec. Approves, requests changes, or discusses.

**Guideline:** If it meets the spec and works, ship it. Perfect is the enemy of done.

### Phase 6: Ship (Will)
Will merges the PR and deploys. Deployment details will vary per project.

---

## Project Spec Template

Every feature or project gets a spec. Save as `/specs/YYYY-MM-DD-short-name.md` in the repo.

```markdown
# [Feature Name]

**Date:** YYYY-MM-DD
**Author:** Fred (on behalf of Lance)
**Status:** Draft | In Progress | Review | Shipped

## Problem
What's broken or missing? Why does this matter?

## Desired Outcome
What does success look like? Be specific.

## User Stories
- As a [user], I want to [action] so that [benefit]
- As a [user], I want to [action] so that [benefit]

## Technical Notes
- Any architecture decisions, constraints, or dependencies
- Which APIs, services, or data sources are involved
- Reference prior work or existing patterns if applicable

## Out of Scope
What are we NOT building right now? (Prevents scope creep)

## Definition of Done
- [ ] Feature works as described in User Stories
- [ ] Tests pass (unit + integration where applicable)
- [ ] UI matches design intent (screenshots in PR)
- [ ] No obvious bugs or broken flows
- [ ] PR description explains what was built and how to test
```

---

## Repo Structure

**Organization:** `pederson-ai` on GitHub

| Repo | Purpose | Status |
|------|---------|--------|
| `pim-lending` | PIM Income Fund — loan servicing & management | Created |
| `rockstep-os` | RockStep Operating System — all RockStep apps | TBD |
| Will's apps | Separate repos per app (e.g., `drum-app`) | As needed |

**Open question:** Should `rockstep-os` be a monorepo containing the lease intelligence engine and future RockStep tools? Or should Daniel's lease engine stay separate? Recommend syncing with Daniel on this.

---

## Communication

| What | Where |
|------|-------|
| Strategic discussions | Lance ↔ Fred (Telegram) |
| Specs and handoffs | GitHub repo `/specs` folder + PR |
| Build questions | Will ↔ Bob Smith (his Telegram) |
| Escalations | Will messages Lance directly |
| Code review notifications | GitHub → Telegram (via OpenClaw) |

---

## Principles

1. **Ship small, ship often.** A working feature today beats a perfect feature next month.
2. **Specs before code.** 30 minutes of scoping saves 3 hours of rework.
3. **Branch per feature.** Never commit directly to `main`.
4. **Definition of Done is law.** If it doesn't meet the DoD, it's not done.
5. **Ask early, not late.** If something in the spec is unclear, ask before building the wrong thing.
6. **Document decisions.** If we decide to change direction, update the spec. Future us will thank present us.
7. **Learn by doing.** Will's job isn't just to ship — it's to understand *why* we're building what we're building.

---

## Will's Growth Path

Will doesn't need to become a software engineer. He needs to become a great **agent operator** — someone who can:

- [ ] Read a spec and break it into tasks for Bob
- [ ] Review a PR and understand what changed (even without reading every line)
- [ ] Recognize when an agent is going sideways and redirect it
- [ ] Test a feature against the spec and document gaps
- [ ] Write clear bug reports and feedback
- [ ] Eventually: scope small features independently

This is a real skill. Elvis Sun (one-person SaaS founder) runs the same pattern at scale. The value isn't in writing code — it's in judgment, context, and knowing what to build.

---

*This doc is v1. We'll update it as we figure out what works.*
