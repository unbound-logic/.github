# `unbound-logic` Charter

**Status:** draft v0.1 (2026-11-26), `Exploratory` until the maintainer ratifies it through a design-review entry. Each principle cites the ratified decisions it was drawn from and states when it should be reopened.

## Purpose

`unbound-logic` designs logic systems from first principles under a zetetic (inquiry-driven) stance: it defaults neither to Platonism nor to pure formalism, and it treats classical and other established logics as valid within their regimes, never as defective. This charter records the design principles its repositories share, so that each new repository and each collaborator, human or AI, settles recurring choices the same way.

The principles **constrain and audit** design decisions; they do not **derive** them. On `audit-universal-existential-import`, plausible readings of the same principles pointed to three different answers before analysis settled the fourth. When principles pull in different directions, record the tension in a design-review entry instead of resolving it silently. A principle with no ratified precedent does not belong here.

## Principles

### 1. Unbound by making boundaries explicit
Every assumption that changes what follows (scope, structural rules, closure, bivalence, completeness) is stated as a declared boundary, constraint or closure condition, never inherited silently.
- **Forbids:** importing a default from classical or modern formal logic without naming it.
- **Tie-break:** prefer the design that turns an assumption into a named, revisable constraint.
- **Precedents:** [`layer1-scope-factorization`][d], [`scope-anchor-unified-core`][d], [`audit-universal-existential-import`][d].
- **Reopen if:** making an assumption explicit leaves a ratified worked example impossible to state.

### 2. Situated inquiry, no global view
Every judgment is relative to an inquiry state `Σ` and to declared boundaries. Information may be partial, and evaluation sees only what `Σ` records.
- **Forbids:** semantics that need facts outside `Σ`, such as reading "not recorded" as "false".
- **Tie-break:** when a rule needs information `Σ` does not hold, the result is `Open`, not a default.
- **Precedents:** [`zetetic-friction-source`][d], [`layer1-dual-polarity`][d], [`layer1-scope-factorization`][d].
- **Reopen if:** a ratified decision needs a fact that no inquiry state could record.

### 3. Completeness is witnessed, never assumed
A claim that something is exhaustive (a cover of a region, the disjointness of two regions, the handles of a domain) holds only when witnessed, and every such witness can be withdrawn.
- **Forbids:** closed-world readings of registries, covers or domains.
- **Tie-break:** an unwitnessed completeness claim grounds nothing; where it would hide a potential conflict, it records an obligation instead.
- **Precedents:** [`audit-cover-non-vacuity-drift`][d], [`audit-unregistered-meet-closed-world`][d], [`audit-universal-existential-import`][d].
- **Reopen if:** a ratified decision needs an exhaustiveness claim that cannot be withdrawn.

### 4. Evidence is reported at its true strength
Every status, label and claim reports exactly the evidence behind it: `Open` versus `Excluded`, `Live` versus `Quarantined` versus `Undetermined`, `Decided` versus `Tested` versus `Proved`. This governs the logic and the way specifications are written and labelled.
- **Forbids:** a status or label that claims more than exists, such as a test name presented as a proof or an obstructed ground reported as authorized.
- **Tie-break:** when unsure, report the weaker status.
- **Precedents:** [`audit-evidence-label-integrity`][d], [`audit-metatheorem-overclaim`][d], [`audit-status-obstruction-mismatch`][d], [`layer1-dual-polarity`][d].
- **Reopen if:** the status or label ladders cannot express the evidence behind a ratified claim.

### 5. Friction without explosion, revision without escape
A contradiction is local: it quarantines what depends on it, preserves what does not, and leaves a revision obligation. Discharging the obligation must not erase the refutation or excise the counterexample ad hoc.
- **Forbids:** explosion (`Ex Falso`); recording a conflict and doing nothing about it; immunizing refinements; retractions that fabricate the opposite polarity.
- **Tie-break:** prefer the revision path that keeps the refutation visible in the history.
- **Precedents:** [`layer1-collision-quarantine`][d], [`layer4-negation-vs-exclusion`][d], [`layer3-boundary-composition`][d], [`audit-m1-criterion-decoupling`][d].
- **Reopen if:** quarantine makes a ratified worked example lose a conclusion that does not depend on the collided item.

### 6. Idealization has a stated price
Established logics are recovered as explicit specializations of a general core. Each specialization names the closure conditions it adds and claims no more scope than they give.
- **Forbids:** presenting a specialization as free, or overstating its scope (for example, finite-domain recovery presented as full first-order recovery).
- **Tie-break:** an idealization enters as a named closure condition at the specialization layer, never as a default of the core.
- **Precedents:** [`scope-anchor-unified-core`][d], [`layer2-classical-boundary-recovery`][d], [`audit-metatheorem-overclaim`][d].
- **Reopen if:** a ratified specialization needs a rule that contradicts the core instead of closing it.

### 7. Specification first, honest projection
The specification defines the semantics on its own terms. An implementation is a projection of it that declares where it approximates, such as finite domains, iteration bounds or tool limits.
- **Forbids:** defining semantics through an implementation's internals, or shaping the logic to a tool's convenience without saying so.
- **Tie-break:** when an implementation and the specification disagree, the implementation is at fault unless a ratified decision changes the specification.
- **Precedents:** [`audit-spec-kernel-coupling`][d].
- **Reopen if:** a ratified semantics can be stated only by reference to an algorithm.

## Maintenance

- The charter lives in `unbound-logic/.github`. Each repository's `AGENTS.md` cites it and keeps its own workflow rules and guardrails.
- Changes follow the design-review process: a ledger entry with the decision, the rejected alternatives and a reopen condition. A principle is added only with a ratified precedent.
- The principles are expected to change as more decisions accumulate; they are a record of how choices have been made, not a creed.

[d]: https://github.com/unbound-logic/logic-spec/blob/main/docs/design-review.md
