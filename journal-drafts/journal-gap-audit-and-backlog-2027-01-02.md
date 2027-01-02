# Journal coverage audit and backlog — 2 January 2027

## Scope and method

Compared the 43 entries currently listed in `journal/index.html` against recent DARKSTAR engineering work and the available public engineering records in DARKSTAR-LABS, DARKSTAR-ROMULUS, DARKSTAR-GRC and the workstation repository. This is a documentary reconciliation, not an independent verification of raw production artifacts. Existing journal URLs and published content are retained.

The journal already covers workstation commissioning, endpoint monitoring, selective hardening, Wazuh, Suricata, legacy infrastructure maintenance, cloud labs, automation, hardware authentication, DFIR, certification and early program design. The strongest gaps are newer work that changed the architecture or established a meaningful validation method.

## New article draft retained

| Draft | Evidence basis | Publication condition |
|---|---|---|
| WAF runtime modernization | DARKSTAR-GRC WAF preparation/acceptance gates and owner-provided test records | Reconcile the 24-hour observation outcome and exact final test/benchmark artifacts. No full-capacity or enforcement claim. |
**AI-assisted security validation is not a separate article.** A December 31 addendum has been added to the existing *Planning Engineering Projects Instead of Counting Labs* entry, extending its December 16–18 AI-assisted SOC planning history. This avoids duplicating the existing narrative while preserving the new operator-led, environment-wide validation decision.

## Existing article already covering ROMULUS

**Do not create a second ROMULUS article.** The journal already contains [Building a Pre-Production Engineering Sandbox](../building-a-pre-production-engineering-sandbox.html), published December 31, 2026. It documents the ROMULUS architecture, dual-stack guest tests, host boundary, startup/runtime guard, rollback and restricted acceptance. The dedicated [ROMULUS commissioning record](https://github.com/scott-renny/darkstar-romulus/blob/main/docs/commissioning.md) is linked from that article. Update the existing article only if a material new acceptance milestone warrants an addendum.

## Existing entries to update, not duplicate

1. **Security Hardening: Proving the Controls, Not Just Installing Them** — add the December 27–28 security maintenance closeout and accurately retain the distinction between bounded technical tests and formal assurance.
2. **Linux Endpoint Hardening** — reconcile ClamAV local detection, Wazuh central correlation, scanner startup and remaining coverage/retention/recovery limits. The current ClamAV preparation document's opening status is stale relative to later sections; update the source record first or clearly point to the later accepted evidence.
3. **Windows Endpoint Monitoring** — add the final event-log retention and collection evidence only after verifying the owning operational record. Keep the 64 historical / 3 fresh event observation, zero observed replay and configured log sizes within its actual test scope.
4. **Bringing an Old Desktop Back to Life** — update only after the Linux Mint installation and post-install validation are complete; separate CMOS/BIOS recovery from later operating-system migration.
5. **Planning the DARKSTAR Expansion** — update ARES only after the revised three-mini-PC design has a stable, approved role allocation. The current public ARES README still describes two M900 Tiny hypervisors and is stale relative to the new three-device planning; do not represent planned hardware as commissioned.

## Additional future articles — create only after implementation or meaningful acceptance

| Candidate | Trigger |
|---|---|
| ARES: designing and commissioning a three-node attack/defence range | Hardware received, roles finalized, isolation and baseline validated |
| Cloud labs: live provider engineering | A substantive AWS/Azure/GCP implementation and validation is complete |
| Home Assistant: local household automation | A first integration is working and security boundaries are documented |
| Actual Budget: private finance workflow | Application deployed and initial category/account structure validated; no private financial data in public journal |
| Disaster recovery: proving the recovery objectives | Independent backup and restoration actually tested with measured results |
| Kestra automation | Runtime commissioned and meaningful workflows implemented |
| Mobile security baseline | Specific device hardening and validation completed |

## Work that should remain in project records or private governance records

Routine package updates, contribution-counter maintenance, repository housekeeping, individual app installations and personal financial details do not need standalone public journal entries. Use project changelogs, commissioning records, private registers or operational notes unless the work produces a distinct engineering lesson or reusable case study.

## Portfolio and publication principles

- Preserve first-person engineering narrative and technical depth.
- Distinguish implemented, tested, planned, deferred and rolled-back work.
- State test scope and limitations beside results.
- Do not turn test counts into broad security or compliance claims.
- Keep internal identifiers in GitHub and the journal where useful; LinkedIn disclosure remains separately restricted by the owner's preference.
- Preserve existing URLs and cross-links.
- New journal artwork follows the approved consistent editorial illustration approach; existing technical diagrams and evidentiary screenshots remain intact.

## Next sequence

1. Review the retained WAF draft against authoritative operational records.
2. Resolve the WAF observation and benchmark evidence before publication.
3. Update the existing ClamAV source record's stale opening status before revising its journal narrative.
4. Reconcile Windows telemetry values against its exact owner record.
5. The 43-entry illustration rollout has been merged; complete a browser-level live-site check when the deployed GitHub Pages site is accessible. Structural link, SVG, alt-text and responsive CSS checks are complete.


## Illustration work merged to main

The approved illustration approach has now been applied to the 43 currently published entries and merged to `main` through [PR #19](https://github.com/scott-renny/scott-renny.github.io/pull/19) (merge commit `0ef21ef`):

- 43 distinct 16:9 SVG editorial illustrations were created under `assets/images/journal/`.
- All 43 journal index cards now reference their own article-specific illustration; no thumbnail asset is shared between entries.
- All 43 article pages now reference the matching illustration and descriptive alt text.
- The existing ROMULUS technical architecture/acceptance diagram was preserved; its new editorial illustration is separate.
- The disaster recovery article received a lead illustration in the article body where none previously existed.
- Existing source-rendered/evidentiary diagrams were preserved rather than replaced with decorative art.
- The `main` branch now contains the rollout. The PR is merged; the site-level browser render check remains unconfirmed.

See [illustration system and image inventory](illustration-system-and-image-inventory.md). The WAF article remains an unpublished draft pending verification of the January 1 production observation. AI-assisted security validation is an addendum to the existing engineering-planning article, not a separate draft. The existing ROMULUS article is not to be duplicated.
