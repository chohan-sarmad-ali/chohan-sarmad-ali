# Sarmad Ali Chohan

**Senior Product Delivery Manager**

I make delivery discipline *executable* — specs that bind, gates that block, and rules a
CI job enforces instead of a meeting.

Domain-agnostic by choice. The mechanics of shipping something correctly and on purpose
transfer between industries; the vocabulary is the only part that changes.

---

## How I run delivery

**Specs bind, or they're just notes.**
On one build, ten numbered specs carry an explicit precedence rule — the contract layer
overrides the subsystem specs when they conflict. Disagreements resolve by reading the
hierarchy, not by booking a meeting.

**Encode the integrity claim as a gate.**
One product's credibility rests on a single claim: it calibrates *how far*, never *which
way*. So that claim is enforced by CI. A linter scans the added lines of every diff for
re-introduced hype — guaranteed returns, win-rate framing, any positive claim to predict
direction — and fails the build. It's deliberately conservative: added lines only, source
and user-facing copy only, and it exempts lines carrying honest-negation markers so the
product's own careful wording doesn't trip it. It's documented as a heuristic tripwire for
a human reviewer, not a proof. Marketing copy is linted like code.

**Put the invariant in CI, not in a wiki.**
Architecture boundaries are enforced by `import-linter` on every push: the encryption
layer is importable from exactly one module, the browser driver from exactly one, and all
network egress from exactly one. A violation fails the build. Nobody has to remember.

**A ship checklist with real blockers, in order.**
Releases run off a numbered checklist. Each step carries its own verification query.
Completed steps are dated. Ordering constraints state *why* — "do this after step 4, so
the workflow is on main before branch protection can require it." At least one item is
marked a hard ship-blocker that stops the release outright. Decisions *not* to enforce
something are written down with the reason, so they get revisited rather than
rediscovered.

**Decide what you won't build, in writing.**
A "what this is *not*" section, committed early. It's the cheapest scope defence there
is, and it survives the enthusiasm of the third month.

---

## What I'm building

Private repositories — working systems rather than portfolio pieces, so the source stays
closed. Happy to walk through any of them.

| System | What it is | Why it's interesting to a delivery person |
|---|---|---|
| **Trading research engine** | Calibrated probabilistic projection engine | Six CI workflows, including a nightly re-calibration job and an automated honesty auditor that lints user-facing copy for hype |
| **Application copilot** | Local-first, human-in-the-loop desktop tool | Ten numbered specs with a precedence hierarchy, CI-enforced architecture boundaries, two mandatory human approval gates — structurally incapable of acting unsupervised |
| **Statistical verdict engine** | Turns a trade history into a confidence-scored verdict | Monorepo with a written doctrine and a founding ADR; design ran storyboard → comps → build |
| **Client platform** | Delivered to production | Fixed scope, five weeks, live on a documented deploy path — CI gates the merge, no deploy secrets in the repository |

---

## Proof

Four of those problems, written up in full — approach rather than internals.

| Case study | The delivery lesson |
|---|---|
| [The binding spec hierarchy](https://github.com/chohan-sarmad-ali/delivery-case-studies/blob/main/01-binding-spec-hierarchy.md) | Conflicts resolve by declared precedence, not by meeting — and the invariants became lint rules |
| [Encoding the integrity claim as a merge gate](https://github.com/chohan-sarmad-ali/delivery-case-studies/blob/main/02-linting-the-claim.md) | Where the exemptions matter more than the rules, because the failure mode that kills a gate is being ignored |
| [Deciding what not to build](https://github.com/chohan-sarmad-ali/delivery-case-studies/blob/main/03-deciding-what-not-to-build.md) | Written refusals, each with its reason attached, so it can be challenged on merit |
| [Fixed scope, and a handover with a hole in it](https://github.com/chohan-sarmad-ali/delivery-case-studies/blob/main/04-fixed-scope-clean-handover.md) | What the runbook got right, and the document that was never written |

The fourth one documents a gap in my own work. A set of case studies where everything went
well is a brochure.

---

## Fork these

| Repository | What it is |
|---|---|
| [delivery-gates](https://github.com/chohan-sarmad-ali/delivery-gates) | Two delivery controls as GitHub Actions. Fails a pull request that changes watched code without recording a decision; fails a release while blockers are unchecked. 31 tests, no dependencies — and it governs itself |
| [delivery-spec-kit](https://github.com/chohan-sarmad-ali/delivery-spec-kit) | Six templates — binding spec with precedence, ADR with a slot for deliberate non-decisions, runbook with an explicit "what not to alert on", ship checklist, milestone-exit gate, handover |
| [delivery-playbook](https://github.com/chohan-sarmad-ali/delivery-playbook) | Which control to add at which stage, what each costs, and — the part nobody writes down — what to skip |

---

## Notes

These systems are built with AI pair-programming; the commit history says so plainly. The
governance around it is the part worth discussing — on the largest of them the standing
rule is that agents may only ever *propose*, never merge, and the CI gates above exist
precisely because a high volume of generated change needs something automatic standing
between it and production.

---

## Contact

- LinkedIn — [sarmad-ali-chohan](https://www.linkedin.com/in/sarmad-ali-chohan)
- Email — chohansarmadali@gmail.com
