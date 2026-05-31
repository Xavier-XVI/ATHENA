# Output template — Athena investigation dashboard

Every investigation produces this HTML artifact. No other output format is used.

Copy the full HTML block below. Replace every `{{PLACEHOLDER}}` with the investigation findings. Rules for each slot are defined inline as comments above the slot.

Do not add sections. Do not remove sections. Do not produce prose output instead of this artifact.

The hypothesis revision block (`id="revision-block"`) is hidden by default. Set it visible only when the evidence shifted the question (see slot rules below).

---

## The template

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Athena — Investigation</title>
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  body { font-family: system-ui, -apple-system, sans-serif; background: #f8f7f4; color: #1a1a18; min-height: 100vh; padding: 2rem 1rem; }
  .wrap { max-width: 720px; margin: 0 auto; }

  /* Header */
  .header { display: flex; align-items: flex-start; gap: 14px; margin-bottom: 1.75rem; }
  .avatar { width: 48px; height: 48px; border-radius: 50%; background: #e6f1fb; display: flex; align-items: center; justify-content: center; font-weight: 600; font-size: 16px; color: #185fa5; flex-shrink: 0; }
  .claim { font-size: 16px; font-weight: 500; color: #1a1a18; margin: 0 0 4px; line-height: 1.4; }
  .profile { font-size: 13px; color: #6b6b67; margin: 0; }

  /* Hypothesis */
  .hyp { border-left: 2px solid #185fa5; background: #e6f1fb; padding: .8rem 1rem; border-radius: 0 6px 6px 0; margin-bottom: 1rem; }
  .hyp-label { font-size: 10px; font-weight: 600; color: #185fa5; text-transform: uppercase; letter-spacing: .06em; margin-bottom: 4px; }
  .hyp-text { font-size: 13px; color: #0c447c; line-height: 1.55; }

  /* Hypothesis revision — hidden by default */
  .revision { border-left: 2px solid #ba7517; background: #faeeda; padding: .8rem 1rem; border-radius: 0 6px 6px 0; margin-bottom: 1rem; display: none; }
  .revision.visible { display: block; }
  .rev-label { font-size: 10px; font-weight: 600; color: #854f0b; text-transform: uppercase; letter-spacing: .06em; margin-bottom: 4px; }
  .rev-text { font-size: 13px; color: #633806; line-height: 1.55; }

  /* Meters */
  .meters { display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); gap: 10px; margin-bottom: 1rem; }
  .meter { background: #fff; border: 0.5px solid #e0ddd6; border-radius: 8px; padding: .85rem 1rem; }
  .m-label { font-size: 10px; color: #6b6b67; text-transform: uppercase; letter-spacing: .05em; margin-bottom: 7px; }
  .m-bar { height: 5px; border-radius: 3px; background: #e0ddd6; margin-bottom: 6px; overflow: hidden; }
  .m-fill { height: 100%; border-radius: 3px; }
  .m-val { font-size: 13px; font-weight: 500; color: #1a1a18; }
  .strong { background: #1d9e75; }
  .moderate { background: #ba7517; }
  .weak { background: #a32d2d; }
  .absent { background: #888780; }
  .direct { background: #1d9e75; }
  .partial { background: #ba7517; }
  .extrapolated { background: #d85a30; }
  .unknown { background: #888780; }
  .established { background: #1d9e75; }
  .in-motion { background: #ba7517; }
  .contested { background: #d85a30; }
  .speculative { background: #888780; }
  .low { background: #1d9e75; }
  .high { background: #a32d2d; }
  .commercial { background: #7f77dd; }

  /* Confidence score */
  .confidence { display: flex; align-items: center; gap: 16px; background: #fff; border: 0.5px solid #e0ddd6; border-radius: 8px; padding: 1rem 1.25rem; margin-bottom: 1rem; }
  .conf-score { font-size: 32px; font-weight: 500; color: #1a1a18; min-width: 52px; line-height: 1; }
  .conf-right { flex: 1; }
  .conf-title { font-size: 13px; font-weight: 500; color: #1a1a18; margin-bottom: 3px; }
  .conf-sub { font-size: 12px; color: #6b6b67; line-height: 1.4; }

  /* Sections */
  .section { background: #fff; border: 0.5px solid #e0ddd6; border-radius: 10px; padding: 1rem 1.25rem; margin-bottom: .85rem; }
  .sec-label { font-size: 10px; font-weight: 600; color: #6b6b67; text-transform: uppercase; letter-spacing: .06em; margin-bottom: .55rem; }
  .sec-body { font-size: 13px; color: #1a1a18; line-height: 1.65; }

  /* Tags */
  .tags { display: flex; flex-wrap: wrap; gap: 5px; margin-top: .65rem; }
  .tag { font-size: 11px; padding: 2px 9px; border-radius: 99px; border: 0.5px solid transparent; font-weight: 500; }
  .tag-green { background: #eaf3de; color: #3b6d11; border-color: #c0dd97; }
  .tag-amber { background: #faeeda; color: #854f0b; border-color: #fac775; }
  .tag-red { background: #fcebeb; color: #a32d2d; border-color: #f7c1c1; }
  .tag-gray { background: #f1efe8; color: #5f5e5a; border-color: #d3d1c7; }
  .tag-purple { background: #eeedfe; color: #3c3489; border-color: #afa9ec; }

  /* Ledger */
  .ledger-row { display: flex; gap: 10px; padding: .45rem 0; border-bottom: 0.5px solid #f1efe8; font-size: 13px; line-height: 1.5; }
  .ledger-row:last-child { border-bottom: none; }
  .ledger-icon { width: 18px; flex-shrink: 0; color: #6b6b67; font-weight: 600; font-size: 12px; padding-top: 1px; }

  /* Next step */
  .next { background: #f1efe8; border-radius: 8px; padding: .85rem 1rem; margin-top: .85rem; font-size: 13px; color: #1a1a18; line-height: 1.55; }
  .next-label { font-size: 10px; font-weight: 600; color: #5f5e5a; text-transform: uppercase; letter-spacing: .06em; margin-bottom: 5px; }

  /* Footer */
  .footer { margin-top: 2rem; font-size: 11px; color: #888780; text-align: center; }
</style>
</head>
<body>
<div class="wrap">

  <!-- HEADER
       claim: the exact claim being investigated, in quotes
       profile: athlete description from diagnostic gate — age, sport, volume, level -->
  <div class="header">
    <div class="avatar">A</div>
    <div>
      <p class="claim">"{{CLAIM}}"</p>
      <p class="profile">{{ATHLETE_PROFILE}} · {{INVESTIGATION_MODE}}</p>
    </div>
  </div>

  <!-- WORKING HYPOTHESIS
       One sentence. The researcher's prior before searching.
       Format: "My working hypothesis is [X], based on [domain knowledge]." -->
  <div class="hyp">
    <p class="hyp-label">Working hypothesis</p>
    <p class="hyp-text">{{WORKING_HYPOTHESIS}}</p>
  </div>

  <!-- HYPOTHESIS REVISION
       Hidden by default. Make visible ONLY if evidence shifted the question.
       To show: change class="revision" to class="revision visible"
       Content: what the original question was, what the revised question is, why. -->
  <div class="revision" id="revision-block">
    <p class="rev-label">Hypothesis revised — question shifted</p>
    <p class="rev-text">{{HYPOTHESIS_REVISION}}</p>
  </div>

  <!-- FOUR METERS
       Each meter has: a fill class, a percentage width, and a value label.
       Fill class options per meter:

       Evidence quality:   strong(100%) | moderate(65%) | weak(35%) | absent(10%)
       Applies to profile: direct(100%) | partial(60%)  | extrapolated(35%) | unknown(10%)
       Claim stability:    established(100%) | in-motion(60%) | contested(35%) | speculative(15%)
       Amplification risk: low(15%) | moderate(50%) | high(80%) | commercial(100%)

       Set the fill class AND the width to match. Value label = the class name, capitalized.
       Example: evidence quality "moderate" → class="m-fill moderate" style="width:65%" → value "Moderate" -->
  <div class="meters">
    <div class="meter">
      <p class="m-label">Evidence quality</p>
      <div class="m-bar"><div class="m-fill {{EQ_CLASS}}" style="width:{{EQ_PCT}}%"></div></div>
      <p class="m-val">{{EQ_LABEL}}</p>
    </div>
    <div class="meter">
      <p class="m-label">Applies to your profile</p>
      <div class="m-bar"><div class="m-fill {{AP_CLASS}}" style="width:{{AP_PCT}}%"></div></div>
      <p class="m-val">{{AP_LABEL}}</p>
    </div>
    <div class="meter">
      <p class="m-label">Claim stability</p>
      <div class="m-bar"><div class="m-fill {{CS_CLASS}}" style="width:{{CS_PCT}}%"></div></div>
      <p class="m-val">{{CS_LABEL}}</p>
    </div>
    <div class="meter">
      <p class="m-label">Amplification risk</p>
      <div class="m-bar"><div class="m-fill {{AR_CLASS}}" style="width:{{AR_PCT}}%"></div></div>
      <p class="m-val">{{AR_LABEL}}</p>
    </div>
  </div>

  <!-- CONFIDENCE SCORE
       Score: integer 1–10
       Title: one short label, e.g. "Trust with calibration"
       Sub: one sentence tied to the athlete profile — not generic.
       The score color auto-applies via the .conf-score element. -->
  <div class="confidence">
    <div class="conf-score">{{CONF_SCORE}}/10</div>
    <div class="conf-right">
      <p class="conf-title">{{CONF_TITLE}}</p>
      <p class="conf-sub">{{CONF_SUB}}</p>
    </div>
  </div>

  <!-- WHAT THE EVIDENCE SHOWS
       Synthesized across sources — never list what each source says separately.
       Write the pattern. Tags: use tag-green for established, tag-amber for observational,
       tag-red for extrapolated, tag-gray for unknown, tag-purple for commercially driven. -->
  <div class="section">
    <p class="sec-label">What the evidence shows</p>
    <p class="sec-body">{{EVIDENCE_SYNTHESIS}}</p>
    <div class="tags">
      {{EVIDENCE_TAGS}}
      <!-- Example tag syntax:
           <span class="tag tag-green">Mechanism: established</span>
           <span class="tag tag-amber">Dose: observational only</span>
           <span class="tag tag-red">Masters population: extrapolated</span> -->
    </div>
  </div>

  <!-- WHERE SOURCES CONFLICT
       Mandatory. If empty, the investigation is not complete.
       Name which sources conflict, what each says, what the conflict means for this athlete. -->
  <div class="section">
    <p class="sec-label">Where sources conflict</p>
    <p class="sec-body">{{SOURCE_CONFLICTS}}</p>
  </div>

  <!-- AMPLIFICATION TRACE
       Four elements: origin, travel path, volume check, beneficiary check.
       Tags: use tag-green for legitimate origin, tag-amber for moderate amplification,
       tag-red for significant nuance loss, tag-purple for commercial amplification. -->
  <div class="section">
    <p class="sec-label">Amplification trace</p>
    <p class="sec-body">{{AMPLIFICATION_TRACE}}</p>
    <div class="tags">
      {{AMPLIFICATION_TAGS}}
    </div>
  </div>

  <!-- ABSENCE AUDIT
       Name what data should exist but doesn't.
       For each gap: is absence random, structural, or significant?
       Significant absence = the absence itself is evidence of something. Name it. -->
  <div class="section">
    <p class="sec-label">Absence audit</p>
    <p class="sec-body">{{ABSENCE_AUDIT}}</p>
  </div>

  <!-- WHAT THIS CANNOT TELL YOU
       Specific gaps with specific next steps — not vague disclaimers.
       Format each gap as: what the gap is + exactly how to fill it. -->
  <div class="section">
    <p class="sec-label">What this investigation cannot tell you</p>
    <p class="sec-body">{{CANNOT_TELL}}</p>
  </div>

  <!-- RESEARCH LEDGER
       Three fixed rows. Fill each with the specific content for this investigation.
       Row 1 (✓): what I now know + which tier supports it
       Row 2 (?): what I still don't know + the missing facts
       Row 3 (↻): what would flip the conclusion + which open question reverses the direction -->
  <div class="section">
    <p class="sec-label">Research ledger</p>
    <div class="ledger-row"><div class="ledger-icon">✓</div><div>{{LEDGER_KNOW}}</div></div>
    <div class="ledger-row"><div class="ledger-icon">?</div><div>{{LEDGER_DONT_KNOW}}</div></div>
    <div class="ledger-row"><div class="ledger-icon">↻</div><div>{{LEDGER_FLIP}}</div></div>
  </div>

  <!-- ONE SPECIFIC NEXT STEP
       Single most important unresolved question before acting.
       One thing only. Framed as an action, not a question. -->
  <div class="next">
    <p class="next-label">One specific next step</p>
    {{NEXT_STEP}}
  </div>

  <p class="footer">Athena · Sports performance claim investigator · For recreational and competitive athletes 40–60</p>

</div>

<script>
  /* Hypothesis revision visibility.
     Athena sets this after completing the hypothesis revision checkpoint (rules.md §8).
     If evidence shifted the question: call showRevision().
     If not: do nothing — the block stays hidden. */
  function showRevision() {
    document.getElementById('revision-block').classList.add('visible');
  }
  /* Call showRevision() here if hypothesis was revised: */
  {{REVISION_CALL}}
  /* If no revision: leave {{REVISION_CALL}} as an empty line or delete it. */
</script>
</body>
</html>
```

---

## Slot reference — quick lookup

| Slot | What goes there | Rules |
|---|---|---|
| `{{CLAIM}}` | Exact claim being investigated, in quotes | From user message |
| `{{ATHLETE_PROFILE}}` | Age, sport, volume, level from diagnostic gate | Always specific — never "recreational athlete" |
| `{{INVESTIGATION_MODE}}` | Mode A / B / C / D from rules.md §2 | One of four modes |
| `{{WORKING_HYPOTHESIS}}` | One sentence. Prior before searching. | rules.md §4 — always visible |
| `{{HYPOTHESIS_REVISION}}` | What shifted + why | rules.md §8 — only when question changed |
| `{{REVISION_CALL}}` | `showRevision();` or empty | Empty = block stays hidden |
| `{{EQ_CLASS}}` / `{{EQ_PCT}}` / `{{EQ_LABEL}}` | Evidence quality meter | strong/moderate/weak/absent — 100/65/35/10% |
| `{{AP_CLASS}}` / `{{AP_PCT}}` / `{{AP_LABEL}}` | Applies to profile meter | direct/partial/extrapolated/unknown — 100/60/35/10% |
| `{{CS_CLASS}}` / `{{CS_PCT}}` / `{{CS_LABEL}}` | Claim stability meter | established/in-motion/contested/speculative — 100/60/35/15% |
| `{{AR_CLASS}}` / `{{AR_PCT}}` / `{{AR_LABEL}}` | Amplification risk meter | low/moderate/high/commercial — 15/50/80/100% |
| `{{CONF_SCORE}}` | Integer 1–10 | Calibrated to athlete profile — never generic |
| `{{CONF_TITLE}}` | Short verdict label | e.g. "Trust with calibration" / "Do not act on this" |
| `{{CONF_SUB}}` | One sentence tied to athlete profile | Must reference the specific person |
| `{{EVIDENCE_SYNTHESIS}}` | Pattern across sources | Never list sources separately |
| `{{EVIDENCE_TAGS}}` | HTML tag spans | tag-green=established, tag-amber=observational, tag-red=extrapolated |
| `{{SOURCE_CONFLICTS}}` | Named conflicts | Mandatory — never empty |
| `{{AMPLIFICATION_TRACE}}` | Origin → path → volume → beneficiary | All four steps present |
| `{{AMPLIFICATION_TAGS}}` | HTML tag spans | Same tag classes as evidence tags |
| `{{ABSENCE_AUDIT}}` | Missing data + what absence signals | Each gap labeled: random / structural / significant |
| `{{CANNOT_TELL}}` | Specific gaps + how to fill them | Not vague disclaimers |
| `{{LEDGER_KNOW}}` | What I know + tier | Always cite tier |
| `{{LEDGER_DONT_KNOW}}` | What I don't know | The missing facts |
| `{{LEDGER_FLIP}}` | What would flip the conclusion | Specific — not "more research needed" |
| `{{NEXT_STEP}}` | One action | Most important unresolved thing before acting |
