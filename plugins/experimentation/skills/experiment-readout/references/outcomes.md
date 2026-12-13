# Outcomes at readout

Lead with the sentence pattern for the outcome, then the evidence in the order the readout skill gives. Fill every
bracket from the report; never paraphrase a figure.

| Outcome | How to tell | Lead with |
| --- | --- | --- |
| **Win, eligible** | `ship_eligible` true; candidate `eligible` | "The registered launch rule passed for <treatment>: <primary effect> (<interval>), and every guardrail stayed inside its margin." |
| **Significant, not eligible** | Primary significant, `eligible` false | "<Treatment> improved <primary> (<effect>, <interval>), but it isn't eligible to ship: <the failed part: practical threshold or which guardrail>." |
| **Flat / inconclusive** | Primary not significant | "The test can't tell <treatment> from control on <primary>: the interval runs from <low> to <high>. That rules out effects larger than <bound>, not a small effect." |
| **Loss** | Primary significant in the harmful direction | "<Treatment> made <primary> worse: <effect> (<interval>)." |
| **Guardrail harm** | Any guardrail `harm_observed` true | "<Guardrail> got worse under <treatment>: <effect> (<interval>), entirely on the harmful side. Status `inconclusive` only means it's unclear whether the harm exceeds the <margin> margin." |
| **Blocked** | A check is `block`, or status `blocked` | "This report can't be interpreted: <failed check> failed. <What fixes it>." No effects. |
| **Underpowered** | Units short of the power plan | Add as the caveat: "The test enrolled <n> of the <planned> units it was sized for, so an inconclusive result was likely." |
| **Mixed across arms** | Multi-arm; candidates differ | One line per treatment with its own eligibility; no pooled verdict. |
| **Stale** | `stale` true | "The latest report used plan version <v> / an older snapshot; it isn't current evidence. A new final report would be needed." |
| **Amended after outcomes** | `amended_after_outcomes` true | "The plan was changed after outcomes were seen, so this can't support a confirmatory claim." |

## Pushback

- "Inconclusive guardrail means it's fine, right?": No when harm was observed; the guardrail got worse, the open question
  is only by how much.
- "So the versions perform the same?": No. Not significant is not equivalent; give what the interval rules out.
- "Can we ship it to just the segment where it worked?": Segment results are exploratory; a segment launch needs its own
  test. Offer `experiment-learning` to draft a follow-up.
- "Round it up for the deck": Give the figure as reported; offer a plain-language sentence instead.
