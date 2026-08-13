# Sarmad Ali Chohan

**Senior Product Delivery Manager**

I make delivery discipline *executable* — specs that bind, gates that block, and rules a
CI job enforces instead of a meeting.

Domain-agnostic by choice. The mechanics of shipping something correctly and on purpose
transfer between industries; the vocabulary is the only part that changes.

---

## How I run delivery

Each of these is written up in full, from a system that actually shipped.

**Specs bind, or they're just notes.**
Ten numbered specs with a declared precedence rule, so a conflict is a lookup rather than a
meeting — and the invariants in the binding layer became lint rules.
→ [The binding spec hierarchy](https://github.com/chohan-sarmad-ali/delivery-case-studies/blob/main/01-binding-spec-hierarchy.md)

**Encode the integrity claim as a gate.**
A product whose credibility rests on one narrow claim, with that claim enforced by CI on
every diff. The exemptions took more design than the rules, because the failure mode that
kills a gate is being ignored, not being evaded.
→ [Encoding the integrity claim as a merge gate](https://github.com/chohan-sarmad-ali/delivery-case-studies/blob/main/02-linting-the-claim.md)

**Decide what you won't build, in writing.**
Numbered refusals, each with its reason attached, so it can be challenged on merit rather
than overturned by whoever is most confident in the room.
→ [Deciding what not to build](https://github.com/chohan-sarmad-ali/delivery-case-studies/blob/main/03-deciding-what-not-to-build.md)

**A handover is only as good as its weakest document.**
What a good deployment runbook does, and the orientation document that never got written —
because handover quality tracks urgency, not importance. This one documents a gap in my own
work; a set of case studies where everything went well is a brochure.
→ [Fixed scope, and a handover with a hole in it](https://github.com/chohan-sarmad-ali/delivery-case-studies/blob/main/04-fixed-scope-clean-handover.md)

**Put the invariant in CI, not in a wiki.**
Architecture boundaries enforced by `import-linter` on every push: the encryption layer
importable from exactly one module, the browser driver from exactly one, all network egress
from exactly one. A violation fails the build. Nobody has to remember.

---

## Tools you can use

| Repository | What it is |
|---|---|
| [delivery-gates](https://github.com/chohan-sarmad-ali/delivery-gates) | Four deterministic gates as GitHub Actions: ADR enforcement, release blockers, link checking, ADR number collisions. Plus an LLM PR reviewer that deliberately cannot block. 72 tests, no dependencies, and it governs itself with its own gates. The ADR guard is on the [GitHub Marketplace](https://github.com/marketplace/actions/adr-guard) and listed in the canonical [architecture-decision-record](https://github.com/joelparkerhenderson/architecture-decision-record) collection |
| [delivery-spec-kit](https://github.com/chohan-sarmad-ali/delivery-spec-kit) | Six templates: binding spec with precedence, ADR with a slot for deliberate non-decisions, runbook with an explicit "what not to alert on", ship checklist, milestone-exit gate, handover |
| [delivery-playbook](https://github.com/chohan-sarmad-ali/delivery-playbook) | Which control to add at which stage, what each costs, and — the part nobody writes down — what to skip |

---

## The AI layer underneath

The systems below are built, not commissioned. What follows is the engineering, stated at the
level I can defend in a technical conversation.

**Direct integration across four providers.** OpenAI, Anthropic, Gemini and xAI, with provider
fallback, prompt and version management, and explicit cost and latency trade-offs rather than
one default model everywhere.

**Agent orchestration with routing, state, and human-approval gates.** On the largest system the
approval gates are structural: it is incapable of submitting anything unsupervised. Two gates,
both mandatory, neither bypassable by the agent.

**Evaluation design.** Pre-registered experiments and null tests on the forecasting engine. The
copilot is provenance-bound: generated claims trace to a source or they do not ship. 167/167
backend tests on that one.

**Around 50 production n8n workflows.** 10+ hours a week saved, lead-response speed improved by
at least 50%.

**One system queues its completions to a Claude Code worker** rather than calling a paid provider
endpoint. That was a delivery-economics decision before it was an engineering one.

---

## What I'm building

Private repositories: working systems rather than portfolio pieces, so the source stays
closed.

| System | What it is | Why it's interesting to a delivery person |
|---|---|---|
| **Trading research engine** | Calibrated probabilistic projection engine | Six CI workflows, including a nightly re-calibration job and an automated honesty auditor that lints user-facing copy for hype |
| **Application copilot** | Local-first, human-in-the-loop desktop tool | Ten numbered specs with a precedence hierarchy, CI-enforced architecture boundaries, two mandatory human approval gates — structurally incapable of acting unsupervised |
| **Statistical verdict engine** | Turns a trade history into a confidence-scored verdict | Monorepo with a written doctrine and a founding ADR; design ran storyboard → comps → build |
| **Client platform** | Delivered to production | Fixed scope, five weeks, live on a documented deploy path — CI gates the merge, no deploy secrets in the repository |

---

## Notes

These systems are built with AI pair-programming; the commit history says so plainly. The
governance around it is the part worth discussing — on the largest of them the standing
rule is that agents may only ever *propose*, never merge, and the CI gates above exist
precisely because a high volume of generated change needs something automatic standing
between it and production.

---

## Elsewhere

**[sarmadchohan.netlify.app](https://sarmadchohan.netlify.app)** is the longer version: four
one-page case studies, short unedited videos, working hours, and a contracting FAQ.

Listed contributor to [seddonym/import-linter](https://github.com/seddonym/import-linter/blob/master/docs/authors.md),
the tool enforcing the architecture boundaries described above.

---

## Contact

- Site: [sarmadchohan.netlify.app](https://sarmadchohan.netlify.app)
- LinkedIn: [sarmad-ali-chohan](https://www.linkedin.com/in/sarmad-ali-chohan)
- Email: chohansarmadali@gmail.com
