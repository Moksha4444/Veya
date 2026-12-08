# Research signals and proposed success metrics

This document records the research figures and evaluation measures described in the Veya product submission. The survey results are exploratory self-reports, not representative market estimates. The success measures and pilot are proposals, not completed outcomes.

## Exploratory survey

The submission describes an 11-question Google Form shared with young online shoppers on 25 October 2026. It states that percentages are calculated from respondents who answered each question. The exported submission does not report the respondent count or enough detail about recruitment and sampling to assess representativeness.

### Purchase experiences

The submission reports that 81% of respondents had found something added or hidden only after paying. The examples reported were:

| Experience reported | Share |
| --- | ---: |
| Delivery or installation shown late | 56% |
| A sponsored product they had not noticed | 50% |
| An extra plan or warranty in the cart | 25% |
| A “No Cost EMI” offer that had a fee | 19% |
| None of these | 19% |

These are multi-select response categories in the source, so the percentages are not expected to sum to 100%.

### Awareness and current checks

| Survey question / response | Share |
| --- | ---: |
| Knew shopping platforms or assistants can earn a commission | 50% |
| Had a vague idea about commissions | 38% |
| Did not know about commissions | 12% |
| Checks with family or friends before a big purchase | 94% |
| Checks reviews or YouTube | 75% |
| Checks price-comparison sites | 69% |

### Delegation and trust

When asked how much they would let an AI assistant do when buying household items, the reported answers were:

| Response | Share |
| --- | ---: |
| Never buy | 50% |
| Buy small things only | 38% |
| Buy anything, but ask above a limit | 12% |

For the question about who respondents would trust to run an independent purchase check, the submission reports: nobody (47%), an independent app they pay for (20%), the shopping platform (20%), a government service (7%), and the AI assistant's own company (7%). Percentages may differ slightly from 100% because of rounding.

## Product interpretation

The survey is used in the submission as an early signal that shoppers encounter unexpected charges or promotions, often seek outside reassurance for expensive purchases, and are cautious about delegating unrestricted buying authority to an AI assistant.

It does not establish market size, willingness to pay at scale, causal effects, or demand for Veya. Those questions would need further research with a disclosed sample, a defined target segment, and behavioural validation.

## Proposed north-star metric

**Material mismatches resolved before payment** — a flagged mismatch that leads the user to switch options, ask the agent to reconsider, or knowingly confirm the original choice after reviewing the evidence.

## Proposed supporting measures

| Measure | Proposed target or use |
| --- | --- |
| Precision of flagged issues | At least 85%, assessed through audit |
| False-alarm rate | Below 10% |
| Median time to complete a check | Below 30 seconds |
| Avoidable cost identified | Track rupee value per household |
| User overrides and subsequent regret | Monitor as a quality guardrail |
| Share of checks labelled “Can't verify” | Monitor as a signal of missing evidence or access |

These are targets and measurement ideas from the concept, not observed performance.

## Proposed pilot

The submission proposes an eight-week pilot with 200 homes. It suggests randomly auditing 10% of purchases that Veya did not flag, to estimate missed mismatches as well as false alarms. A real pilot would need a clear consent process, pre-defined mismatch criteria, and a documented audit method.

## What should be validated next

1. Whether people can and will provide a sufficiently complete agent decision record with consent.
2. Whether comparable product specifications, total costs, and incentive disclosures can be sourced reliably.
3. Whether Veya can meet its proposed precision and false-alarm guardrails without creating alert fatigue.
4. Whether users understand the difference between a verified mismatch, a conflict signal, and information that cannot be verified.
5. Whether the value of an independent check supports the proposed family subscription model.
