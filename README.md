# Report Z

Turn a survey, interview notes or a service log into a report your team can check. Trace a sentence back to its source, turn a finding into a figure or review a design before it goes live.

> **Installing v0.2.0?** Report Z is the new name for Report Skills. The [published package](https://github.com/swetankz/report-skills/releases/tag/v0.2.0) still uses `swetankz/report-skills`, plugin ID `report-skills` and the original skill commands. Seeing **Report Skills** in Codex is expected. This name change adds no new install path or command.

## Try one finding in Codex

**1. Install one skill.** If you already have the plugin, skip to step 2. Otherwise, paste this into Codex with the skill installer available.

```text
$skill-installer Install only https://github.com/swetankz/report-skills/tree/v0.2.0/skills/evidence-first-report into my personal Codex skills directory. Keep the exact tag and stop if a copy already exists.
```

**2. Restart Codex** and start a fresh task in an empty, writable project. Check that `$evidence-first-report` appears in the skill picker. The example below includes all the data you need.

```text
$evidence-first-report Write a one-page Markdown decision brief for the
CivicAssist design team. Should a booking pilot keep a staff option?
Use only this fictional June 2030 survey, cutoff 30 June 2030 inclusive.
SYN-S1, Synthetic Civic Lab, 15 June 2030, supplied in full here for
local use. Of 500 respondents, 310 would try the assistant, 405 require
a human option and 180 need language support. Answers can overlap.
Cite SYN-S1 inline. Validate the source, evidence and claim records before
drafting. Include limitations and review logs. Save locally and stop for review.
```

**3. Check the result.** Open `report-draft.md` and follow a claim through `claim-ledger.csv` and `evidence-register.csv` to `source-register.csv`. You should be able to reproduce this finding.

> **405 of 500 respondents (81%) required a human option.** In the same survey, 310 of 500 (62%) said they would try the assistant (SYN-S1).

Keeping a staff route is a design recommendation. The survey cannot tell you how many people will actually book or how the two groups overlap. Look for that distinction in the draft and `review-log.md`.

**If stuck**, check the [installer and session steps](docs/installation.md#troubleshooting). If a register fails validation, ask Codex to show the failed field, correct it from the supplied row and revalidate all three files before drafting. Leave unknowns open.

## From evidence to publication

```mermaid
flowchart TD
    A[Question and sources] --> B[Validate records and draft]
    B --> C{Human approves this content version?}
    C -->|Revise| B
    C -->|Yes| D[Create figures, layout or local site]
    D --> E[Check coverage, accessibility and motion]
    E --> F{Human approves this candidate?}
    F -->|Revise| D
    F -->|Yes| G{Separate approval for exact release and destination?}
    G -->|No| H[Keep local]
    G -->|Yes| I[Release within scope and verify]
```

**Workflow in words.** Validate sources and claims before writing. Review and approve the exact text before adapting it. Check the design or site, fix issues and get the candidate reviewed again after changes. Stop locally unless a person separately authorizes the exact version, destination, access and action. Verify the live result before calling it released.

## Choose your next task

The [11-skill field guide](docs/skill-catalogue.md) follows CivicAssist from survey to handoff. Each entry includes a prompt, the inputs it needs and an output you can inspect. Use any specialist by itself or install the [whole plugin](docs/installation.md#install-the-complete-plugin-in-codex) for a multi-stage project.

- **Research and figures** · `$evidence-first-report` and `$editorial-data-storytelling`
- **Layout and web** · `$report-visual-system` and `$interactive-report-publisher`
- **Quality checks** · `$visual-hygiene-auditor` and `$motion-performance-qa`
- **Adaptation and credit** · `$report-content-repurposer` and `$creative-artifact-provenance`
- **Explicit invocation only** · Type `$report-skills` to coordinate work, `$pencil-safe-editor` for a live Pencil target or `$sites-release-manager` for Sites preparation. Naming a topic alone cannot activate these three.

## Project notes

[Installation and platform status](docs/installation.md#platform-validation-status) · [Architecture](docs/architecture.md) · [Limitations](docs/limitations.md) · [Evaluation](docs/evaluation.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)

Public examples are synthetic. Keep private reports, source files, credentials and deployment details out of public contributions. Edit `source/` and generate `skills/` with `scripts/build_skills.py`. See the [release checklist](docs/release-checklist.md) for packaging and verification.

Official plugin validation for **v0.2.0 GitHub-only** is **NOT RUN—unavailable in audited tooling**. This exception applies only to that version and channel. It confers no validator pass.

[MIT license](LICENSE) · Maintained by Swetank Gawde · [Release history](CHANGELOG.md)
