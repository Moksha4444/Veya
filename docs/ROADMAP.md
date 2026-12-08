# Proposed roadmap

This roadmap translates the product submission into validation and development stages. It is a proposed direction, not a committed delivery schedule.

## Stage 1 — Validate the core shopping check

**Goal:** Establish whether a short, evidence-led review helps people make better-informed decisions on consequential household purchases.

- Test the existing prototype with people who make or influence household purchases.
- Validate the purchase threshold, rule-setting flow, and explanation of each verdict.
- Test the air-conditioner, refrigerator, washing-machine, television, and mixer scenarios.
- Check whether users distinguish a material mismatch from a disclosed conflict and from “Can't verify”.
- Define an audit rubric before measuring precision or false alarms.

**Evidence to collect:** task completion, time to review, comprehension of evidence, decisions after seeing a flag, and reasons for overrides.

## Stage 2 — Establish consent-based data access

**Goal:** Move from illustrative records to a trustworthy, read-only decision-review workflow.

- Define a minimal decision-record format covering the user's request, the agent's recommendation and rationale, considered options, cart contents, and payment terms.
- Specify explicit, revocable user consent and a clear data-retention policy.
- Preserve source and timestamp information for product facts and incentive disclosures.
- Treat unavailable or incomplete evidence as “Can't verify”, rather than inferring wrongdoing.
- Keep the boundary read-only: Veya should not buy, edit a cart, or block a transaction.

This stage depends on agent and data-provider access that is not part of the current prototype.

## Stage 3 — Prove quality and trust

**Goal:** Measure whether Veya's checks are useful, accurate, and proportionate.

- Run the proposed eight-week, 200-home pilot only after the data and consent foundations are in place.
- Audit a random 10% of unflagged purchases, as proposed in the submission, to look for missed mismatches.
- Report precision, false alarms, “Can't verify” frequency, review time, and user overrides.
- Investigate cases where a user overrides a warning and whether the decision later leads to regret.
- Publish transparent accuracy and limitation reporting so Veya is also accountable.

The proposed targets in the submission are at least 85% audited flag precision, a false-alarm rate below 10%, and a median check time below 30 seconds. They have not been demonstrated.

## Stage 4 — Expand only after the first use case works

The submission suggests extending beyond large household purchases to phones and two-wheelers, followed later by insurance, loans, and subscriptions. Expansion should follow evidence that the original shopping use case works; each category would need its own requirements, evidence standards, and risk review.

The submission also identifies a family mode as a future direction, reflecting household decisions made on behalf of parents or other family members.

## Product principles to preserve

- User-funded incentives; no seller commissions, advertising, or sponsored rankings.
- Read-only access and user control over the final decision.
- Evidence and source visibility rather than unsupported accusations.
- “Can't verify” when the available evidence is insufficient.
- Friction concentrated on consequential decisions, not every small purchase.
