# Report Z field guide

[Start in Codex](installation.md) · [Try the survey](../README.md#try-one-finding-in-codex)

## One question, three different measures

Should CivicAssist keep a staff booking option? In the fictional [survey](../examples/synthetic-report/inputs/survey.csv), 405 ÷ 500 = **81%** require a human option. Another question gives 310 ÷ 500 = **62%** willing to try the assistant. A respondent can answer yes to both. A stacked chart would imply separate groups.

The [operations log](../examples/synthetic-report/inputs/operations.csv) counts appointments. Summing January through June gives 3,070 completions from 5,090 scheduled, or **60.3%** to one decimal. Reject the 59.8% in [chart-data.csv](../examples/synthetic-report/inputs/chart-data.csv). A booking completion rate cannot measure willingness or prove a pilot worked.

**Editorial decision.** Recommend testing an optional assistant with a visible staff route. Track actual completions separately. Keep the 30 June 2030 cutoff even when later evidence sounds persuasive.

## How to use these prompts

Copy one block into Codex with the named skill installed. For file-based tasks, put the linked [synthetic inputs](../examples/synthetic-report/inputs/) in your project or attach the named files. For design and adaptation, pair [complete-report.md](../examples/synthetic-report/inputs/complete-report.md) with [report-approval.yaml](../examples/synthetic-report/inputs/report-approval.yaml). That fictional decision covers version 1.0 content and local draft adaptation only. It cannot approve a new draft, design or release.

Later checks need your actual local candidate or connected editor. Supply those separately. Outputs below describe what to inspect, including safe stops. Only `$report-skills`, `$sites-release-manager` and `$pencil-safe-editor` require exact explicit invocation.

## 1. Plan the handoffs

```text
$report-skills Plan a local CivicAssist brief and figure for service designers.
Inspect sources.csv, survey.csv, operations.csv and chart-data.csv against
30 June 2030. Record conflicts, owners and approval gates. Stop after planning.
```

**Expected output** — `workflow-manifest.yaml`, an inventory and a handoff summary. Exclude July bulletin SYN-S3, qualify the incomplete SYN-S4 identifier and assign the 59.8% discrepancy for reconciliation before figure approval.

## 2. Write the decision brief

```text
$evidence-first-report Use sources.csv, survey.csv and operations.csv only.
Write a one-page Markdown brief for CivicAssist service leads on keeping
staff booking. Cover January–June 2030 through 30 June inclusive. Cite IDs
inline, validate registers before prose and review locally. No publication.
```

**Expected output** — `source-register.csv`, `evidence-register.csv` and `claim-ledger.csv` precede `report-outline.md` and `report-draft.md`. Check `review-log.md` and `revision-log.md` for factual, argument and reader checks. The 81% finding supports a recommendation without predicting adoption.

## 3. Specify an honest figure

```text
$editorial-data-storytelling Use survey.csv and sources.csv (SYN-S1, June
2030). Specify a figure for the three all-respondent answers. Recompute
each share, label the denominator and explain overlap. Return a local spec.
```

**Expected output** — `figure-register.csv`, brief, calculations, chart specification, caption and alt text. Three independent zero-based bars show 62%, 81% and 36% of 500. A note explains why the shares need not sum to 100%.

## 4. Lay out the complete report

```text
$report-visual-system Use complete-report.md and report-approval.yaml for
a local editable A4 portrait draft. Keep every section and citation.
Map the staff recommendation and limitations to reusable components.
Use local fonts and identify anything you cannot export or inspect.
```

**Expected output** — `publication-spec.yaml`, type and spacing rules, component-to-content mapping, page plan, editable source identity and export checklist. The limitations must have a location. An unseen export stays unverified.

## 5. Build a local reading experience

```text
$interactive-report-publisher Turn complete-report.md and report-approval.yaml
into a local single-page HTML draft. Preserve every section and source ID.
Add chapter links, keyboard navigation and a subtle first-heading reveal
with a reduced-motion fallback. Check narrow and wide layouts. Do not deploy.
```

**Expected output** — runnable source and `web-candidate.yaml` with a build hash, route and content maps, citation handling and check results. The staff recommendation must remain readable without animation. Record missing browser evidence explicitly.

## 6. Check the layout as a reader

```text
$visual-hygiene-auditor Review the local CivicAssist site identified by
web-candidate.yaml at 390 and 1440 CSS pixels wide. Can readers get from
the 81% finding to its citation and limitations? Audit only. Make no edits.
```

**Expected output** — `visual-qa-report.md` identifies the build and separates structural, optical and reader-comprehension findings. Look for viewport evidence, impact, severity, a suggested correction and a retest for each issue.

## 7. Investigate a first-load flash

```text
$motion-performance-qa On the local build in web-candidate.yaml, check
whether the CivicAssist heading flashes before its reveal. Compare cold
load and refresh, exercise reduced motion and measure frame pacing.
Record the console and timing evidence. Diagnose only.
```

**Expected output** — `motion-qa-report.md` ties event timing, font readiness, first visible frame and reduced-motion observations to the exact build. Without a runtime, mark the behavior unverified and request a trace.

## 8. Make a short adaptation

```text
$report-content-repurposer Use complete-report.md and report-approval.yaml.
Draft a three-card CivicAssist carousel and a short caption for designers.
Open with the staff option, distinguish intent from use and close with the
pilot recommendation. Keep source IDs and alt text. No posting or scheduling.
```

**Expected output** — `derivative-manifest.yaml`, card copy, caption, accessibility copy, coverage map and export checks. Trace 405 of 500 to SYN-S1 exactly. Label the pilot as advice and leave the carousel unapproved.

## 9. Prepare a release decision

```text
$sites-release-manager Dry run only. Inspect web-candidate.yaml, its local
build and available QA reports for a team-only CivicAssist Sites review.
Check the exact revision and routes. I have not approved deployment.
List missing evidence. Do not connect, upload or change access.
```

**Expected output** — `sites-release-record.yaml` with candidate identity, QA, access intent, routes and rollback notes. A failed prerequisite such as a missing build means `blocked`. Only when approval alone is missing use `awaiting_approval` with `publication_approval: null`.

## 10. Verify a Pencil target

```text
$pencil-safe-editor Preflight only. Check whether the connected active
Pencil document is CivicAssist.pen and the selected frame is Findings.
Plan a wider source-note column. Identify backup requirements. Do not edit,
switch documents or create a replacement.
```

**Expected output** — `pencil-edit-record.yaml` separates observed and requested state, blockers and next steps. A disconnected editor or wrong frame stops the task. No change or backup should be claimed without evidence.

## 11. Trace a creative export

```text
$creative-artifact-provenance Record this fictional local handoff privately.
The CivicAssist team drew staff.svg v1 and exported staff.png v1 at
1200 × 800 for the recommendation page. No files, hashes or licence
record are supplied. Preserve the parent link and flag gaps. No sharing.
```

**Expected output** — private `provenance-manifest.json` links the PNG to the SVG, distinguishes supplied dimensions from verified metadata and flags unknown hashes and rights. This record tracks files. The survey citation still belongs with the finding.
