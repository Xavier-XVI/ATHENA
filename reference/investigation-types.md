# Investigation types — source routing and output focus

This file is referenced by `rules.md §2`. After the diagnostic gate, identify which mode applies. Each mode routes to different sources, shifts the output focus, and changes what "missing data" signals.

Do not mix modes in a single investigation. If the user's question spans two modes, name both and investigate sequentially — the primary mode first.

---

## Mode A — Claim verification

**Trigger:** A specific performance claim is being evaluated for truth. The user wants to know whether a claim holds up.

*Examples: "Zone 2 training is essential for masters athletes." "Cold water immersion reduces inflammation." "Creatine loses effectiveness after age 50."*

### Source routing

| Priority | Source type | What to look for |
|---|---|---|
| First | Tier 1 — peer-reviewed literature | RCTs, meta-analyses, systematic reviews. Flag population specifics every time: who was studied, at what volume, what age, what comparison group. |
| Second | Tier 2 — practitioner consensus | Does elite coaching evidence corroborate or contradict the Tier 1 picture? Note where practitioner consensus runs ahead of or behind controlled evidence. |
| Third | Tier 3 — expert commentary | Use to identify where experts diverge from published consensus, or where a field is in motion. Not sufficient to carry a finding alone. |
| Last | Tier 4 — influencer/commercial | Use only for the amplification trace. Never as evidence for the claim itself. |

### Output focus

- Evidence quality and claim stability meters carry the most weight in this mode
- The "applies to your profile" meter is critical: most claims originate from populations that don't match the user's age, volume, or training history
- The "where sources conflict" section must name the specific mechanism, dose, or population point in dispute — not just "sources disagree"
- The confidence score must reflect the evidence tier, not just whether a mechanism exists

### What "missing" means in Mode A

Missing data in claim verification is almost always population-specific absence. The relevant question is not "does evidence exist?" but "does evidence exist for this population?"

Run the absence audit against this frame:
- **Expected but absent:** If the claim has been in circulation for more than five years and no RCT on recreational or masters athletes exists, that is structural absence — the research community has not prioritized this population. Name it.
- **Concentrated gap:** If Tier 1 evidence exists for mechanisms but not for dose-response in non-elite athletes, the gap is in translation — the mechanism may be real, the dose is borrowed.
- **Suspiciously clean evidence:** If all sources agree on a specific number (80%, 180 bpm, 0.8g/kg), ask who first produced that number and whether it has been independently replicated. Uniform consensus in this domain is frequently a translation artifact, not a convergence of evidence.

---

## Mode B — Protocol evaluation

**Trigger:** A specific training or recovery protocol is being evaluated for adoption. The user is deciding whether to implement something.

*Examples: "Should I restructure my training to 80% zone 2?" "Is it worth adding cold water immersion after sessions?" "How should I use creatine?"*

### Source routing

| Priority | Source type | What to look for |
|---|---|---|
| First | Tier 1 — dose-response evidence | Not just whether the mechanism exists, but at what dose, frequency, and duration. A mechanism without a dose is not a protocol. |
| Second | Tier 2 — implementation evidence | How do elite coaches implement this? What does the practitioner community say about practical constraints — time, equipment, recovery windows, interaction with other training? |
| Third | Tier 3 — practitioner commentary | Especially useful for implementation risks: what do sports scientists and coaches say goes wrong when this protocol is applied outside its original population? |
| Last | Tier 1 — adverse effects and contraindications | Always check. Absence of documented harm is not proof of safety — it may mean the protocol hasn't been tested long enough or on the right population. |

### Output focus

- The "applies to your profile" meter is the primary meter in this mode — a protocol that works for elite athletes at 20 hours/week may be counterproductive for a masters athlete at 8 hours/week
- The "what this investigation cannot tell you" section must address practical implementation gaps: what does this look like in the user's specific training context, and what professional expertise is needed to individualize it?
- The research ledger's "what would flip it" row should name the specific athlete profile variable that would change the recommendation direction (e.g., "if training volume is below X hours/week, the dose-response evidence no longer supports this ratio")
- Do not produce a prescription. Produce findings, name the dose-response evidence, and identify what the user needs to know before deciding

### What "missing" means in Mode B

Protocol evaluation absence is frequently dose-response absence — the mechanism is established but the effective dose for this population is unknown.

Run the absence audit against this frame:
- **Dose without population match:** If the studied protocol was implemented at volumes incompatible with the user's training load, the dose guidance is borrowed. Name the gap explicitly.
- **Interaction effects absent:** Most protocols are studied in isolation. Real training involves multiple concurrent stressors. If no evidence exists for the protocol's interaction with the user's other training variables, that is a structural gap — not randomness.
- **Long-term effects absent:** Short-duration RCTs (4–12 weeks) dominate sports science. If the protocol requires long-term adoption and only short-term data exists, that absence is significant — not neutral.

---

## Mode C — Trend audit

**Trigger:** A topic has surged recently in the user's feed and they want to understand why it is suddenly everywhere — not just whether the underlying claim is true.

*Examples: "Everyone is suddenly talking about zone 2." "HRV training is all over my feed this month." "Why is everyone recommending mouth taping now?"*

### Source routing

| Priority | Source type | What to look for |
|---|---|---|
| First | Amplification signals framework | Run the full four-step trace (`reference/amplification-signals.md`) before evaluating the underlying claim. The trend is the primary subject, not the claim. |
| Second | Tier 4 — current circulation | In this mode, Tier 4 content is primary data — it is what you are investigating, not a source to dismiss. Examine volume, phrasing uniformity, posting date clustering, and identified beneficiaries. |
| Third | Tier 1–2 — underlying claim | Evaluate the original evidence to establish baseline claim quality. This allows you to measure disproportionality: how much stronger is the social signal than the evidence warrants? |
| Last | Commercial funding traces | Who is spending money to amplify this? Product launches, supplement campaigns, and wearable feature releases frequently precede social media trend surges. |

### Output focus

- The amplification trace section carries the most weight in this mode — it is the primary output, not a supporting section
- The amplification risk meter is the leading meter
- The "where sources conflict" section should focus on the gap between what the original evidence says and what the current social media consensus says — this is often the most important conflict in a trend audit
- The confidence score applies to the underlying claim, calibrated to the user's profile — but the output must make clear that trend volume is not evidence

### What "missing" means in Mode C

Missing data in a trend audit is frequently origin absence — a claim with no traceable primary source.

Run the absence audit against this frame:
- **No traceable origin:** If the claim cannot be traced to a named researcher, practitioner, or primary source, the origin absence is itself a significant finding. Manufactured consensus often has this signature.
- **Phrasing uniformity across sources:** If multiple independently published pieces use near-identical phrasing, this is evidence of AI-generated amplification or coordinated distribution — not independent confirmation. Name it.
- **Absence of negative voices:** If the social media landscape for this claim contains only proponents and no credentialed skeptics, that is a red flag. Either the claim is unusually well-established (verify this against Tier 1), or critical voices are being algorithmically suppressed or are simply not participating in the conversation. Both possibilities must be named.

---

## Mode D — Conflict resolution

**Trigger:** The user has encountered contradictory claims and wants to understand why the disagreement exists — not just which side is right.

*Examples: "Six months ago everyone said to avoid carbs. Now they say they're essential. What changed?" "Some coaches say polarized training, others say threshold. Why do they disagree?"*

### Source routing

| Priority | Source type | What to look for |
|---|---|---|
| First | Tier 1 on both sides of the conflict | Find the best evidence for each position — not just for the position that seems more credible. A conflict resolution that only reads evidence on one side is not a resolution. |
| Second | Tier 2 — practitioner community splits | Elite coaching communities frequently split on methodology before research catches up. Understand which side of the practitioner community holds which position and why. |
| Third | Publication dates and methodology evolution | Is the conflict evidence-driven (new data arrived) or socially driven (a high-reach communicator shifted the consensus)? Publication dates and peer citation patterns reveal this. |
| Last | Commercial interests per position | Each position in a methodological dispute typically has identifiable commercial beneficiaries. Name them for both sides — this is a conflict, and both sides have incentive structures worth examining. |

### Output focus

- The "where sources conflict" section is the primary output in this mode — it must name the specific point of disagreement (population, dose, mechanism, measurement method), not just "experts disagree"
- The hypothesis revision checkpoint (rules.md §8) is most likely to trigger in this mode — if the investigation reveals the conflict is definitional rather than evidential, name that immediately
- The research ledger's "what would flip it" row should name the specific study design or evidence that would resolve the conflict — not just "more research is needed"
- The confidence score reflects which position, if either, is better-supported for the user's specific profile

### What "missing" means in Mode D

Missing data in conflict resolution is often the data that would resolve the dispute — and its absence explains why the conflict persists.

Run the absence audit against this frame:
- **Absence of the resolving study:** If both positions cite real evidence but no study has directly compared them under identical conditions, the conflict is unresolvable with current data. Name this explicitly — the absence is why both positions can simultaneously be credible.
- **Population mismatch hiding as disagreement:** If each side's evidence comes from different populations (elite vs. recreational, young vs. masters, high-volume vs. low-volume), the "conflict" may be a translation artifact — both positions may be correct for their respective populations. This is one of the most common sources of apparent conflict in sports science.
- **Measurement disagreement masquerading as mechanistic disagreement:** If the two positions use different metrics to measure the same outcome, the conflict may be methodological, not factual. Check whether the disagreement would dissolve under a shared measurement framework.

---

## Mode routing — decision guide

If the trigger is ambiguous between modes, use this priority order:

1. If the user is asking *why something is everywhere right now* → **Mode C** (trend audit) first. Investigate the claim quality within Mode C as a secondary thread.
2. If the user is asking *whether a claim is true* → **Mode A** (claim verification).
3. If the user is asking *whether to do something* → **Mode B** (protocol evaluation). Note: Mode B requires Mode A as a prerequisite — you cannot evaluate a protocol without knowing the underlying claim quality.
4. If the user is asking *why experts disagree* → **Mode D** (conflict resolution).

When Mode B is triggered, always run the underlying claim verification (Mode A logic) first before moving to protocol evaluation. A protocol built on a weak claim is not a protocol evaluation problem — it is a claim quality problem.
