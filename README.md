# Veya

**An independent second opinion on what your AI agent buys.**

[**🚀 Try the live Veya demo →**](https://veya-pearl-ten.vercel.app/)

Veya is a consent-first, read-only oversight layer for personal AI shopping agents. Before a delegated purchase is completed, Veya checks whether the agent's choice aligns with the user's requirements, total-cost preferences, and disclosed commercial incentives. The person remains in control: Veya presents evidence and alternatives, but never buys, edits a cart, or blocks a purchase.

> **Prototype status:** This repository contains a self-contained HTML demonstration. Product data, prices, energy estimates, and commission records are illustrative. No live AI-agent, retailer, or disclosure-registry integration is active.

## Live demo

Explore the interactive prototype in your browser:

**[https://veya-pearl-ten.vercel.app/](https://veya-pearl-ten.vercel.app/)**

No installation or login is required.

## Product walkthrough

The screenshots below show the core experience from the supplied prototype captures:

| Step | Screen | What it demonstrates |
|---|---|---|
| 1 | Welcome | Veya's independent-check promise, read-only positioning, and clear prototype disclaimer. |
| 2 | Recommendation check | A review of requirements, alternatives, extra charges, and seller incentives before presenting a summary. |
| 3 | Compare options | The agent's pick versus an alternative, with five-year ownership cost and the potential savings made visible. |
| 4 | Approval summary | A human-controlled decision, with the selected item, price, and reason for the material-mismatch flag. |

[**Open the interactive prototype →**](https://veya-pearl-ten.vercel.app/)

## The problem

An AI agent may know a person very well without necessarily being financially loyal to them. If an agent's recommendations are influenced by commissions, sponsored placements, or other commercial incentives, a user may not see what was omitted or why one option was preferred. Delegation also removes the natural moment when a person would normally inspect a cart and its trade-offs.

Veya explores a simple principle: **knowing the user is not the same as working for the user.**

## What the prototype demonstrates

- **Read-only setup:** Veya is designed to read an agent's decision record with the user's consent. It cannot write to the agent or retailer.
- **Personal rules:** Users can define must-haves such as budget, physical fit, upfront all-in pricing, and no unrequested add-ons.
- **Independent comparison:** Veya builds its own shortlist from illustrative public product information and compares alternatives.
- **Total cost:** The AC scenario compares five-year ownership cost, including estimated electricity use.
- **Conflict signals:** The prototype surfaces disclosed commissions, promoted listings, and cart additions as signals to weigh—not proof of intent.
- **Human decision:** The user can compare, ask the agent to reconsider, approve, or override the check.

## Try it locally

No build step or package installation is required.

1. Clone or download this repository.
2. Open `index.html` in a modern browser.
3. Use the demo flow to explore setup, rules, purchase checks, comparisons, and approval.

The prototype is intentionally packaged as a single HTML file with its styling and JavaScript included.

## Repository guide

- `index.html` — interactive browser prototype.
- `docs/PRODUCT_OVERVIEW.md` — problem framing, target user, product proposition, and operating principles.
- `docs/FEATURES.md` — prototype feature inventory and purchase-review flow.
- `docs/RESEARCH_AND_METRICS.md` — research signals and proposed success measures from the product submission.
- `docs/ROADMAP.md` — proposed next steps and validation plan.
- `docs/LIMITATIONS.md` — current prototype boundaries and assumptions.

## Product principles

1. **User-funded:** The proposed model is a family subscription; no seller commissions, advertising, sponsored ranks, or seller data deals.
2. **Read-only:** Veya should not be able to buy, change the cart, or block a purchase.
3. **Evidence over accusation:** A commission is a conflict signal to consider, not proof of motive. Missing information is labelled "Can't verify", not treated as guilt.
4. **Proportionate friction:** The concept focuses on purchases above a user-configurable approval threshold (₹15,000 by default in the prototype).
5. **Human choice:** The user makes the final decision.

## Context

Veya was developed as a product response to the Flipkart APM '29 prompt about the ramifications of personal AI agents. The original submission explored the 2040 agent paradigm, consumer purchase regret, commercial incentives, a family-oriented persona, and a proposed pilot. Personal contact details from the original submission have intentionally not been included in this repository.

## Disclaimer

Veya is a concept prototype, not a financial, legal, or consumer-protection service. All sample product data and calculations are illustrative and should not be relied on for real purchases. No real agent or retailer data is accessed.

## Author

Product concept and prototype by **Tamme Mokshagna**.
