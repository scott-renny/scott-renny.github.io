# WAF Runtime Modernization: Making Security Changes Without Losing the Application

**Proposed date:** December 31, 2026  
**Status:** Evidence-bounded draft — publication remains gated on a verified production observation review.

A web application firewall is only useful if it can inspect the traffic it is meant to protect without breaking the application around it. That became the central engineering problem in this round of work.

The work was not simply a matter of enabling more rules. It involved changing the application runtime and its supporting components, validating the replacement executable, and keeping the security change separate from the decision to expand inspection or enforce blocking.

## Start with the application, not the rule count

The environment has several different kinds of application traffic: ordinary pages, APIs, authentication flows, uploads, long-lived connections and streaming responses. Treating all of those paths as interchangeable would make a WAF rollout difficult to reason about.

The production remediation record examined five updated findings: four were recorded as remediated, one targeted advisory (GO-2026-6974) was no longer reported by the pinned scanner, and four other findings remained for review (GO-2026-6810 through GO-2026-6813). This is a scanner comparison, not automatic risk acceptance or proof that the remaining findings are harmless.

The production preparation record also recorded six local records matched centrally and 20 HTTPS endpoints checked. Those bounded checks do not prove every application route is covered.

## Runtime modernization and compatibility testing

The candidate was built as Caddy v2.11.9 with the minimal JOSE dependency migration and the Coraza WAF module. The candidate binary identity and evidence manifests were checked. The saved laboratory work included binary/multipart processing, JSON request processing, WebSocket and server-sent-event behavior, and comparative regression.

The recorded application compatibility suite passed 57 of 57 checks across disabled, detection and enforcement test configurations. A separate streaming suite passed 11 of 11 check groups, including WebSocket text/binary integrity and SSE event ordering/timing. The comparative baseline-versus-optimized run retained the tested application results and streaming results, with no observed differences in those test cases and matching recorded rule metadata.

These are bounded laboratory results. The 136 expected comparisons represent the baseline and optimized sets of 57 application checks plus 11 streaming check groups; they are not 136 unique production application tests. Production applications were not tested.

## What the prefilter experiment did — and did not — show

A separate JSON-processing experiment completed 96 functional requests across 4, 32, 128 and 256 KiB payloads, using single-value and multiple-field shapes. JSON processing was confirmed in the tested configurations. With the experimental regex prefilter enabled, measured processing time was approximately 40.4%–46.1% lower than the prefilter-off comparison across those recorded cases.

That result is limited to this isolated, single-concurrency laboratory characterization. It does not establish production throughput, sustained capacity, equivalent security decisions for every possible payload, or a safe production policy change. The evidence explicitly records that full detection equivalence and production performance were not validated. No CRS rules were removed, no anomaly thresholds changed and no production policy was modified by this experiment.

## The resource question remains important

The refined laboratory benchmark used repeated 800-request runs and recorded throughput, latency percentiles, CPU time and process RSS. It showed measurable WAF overhead against the disabled control, including a higher p99 latency and memory footprint. These are observations from a controlled laboratory workload, not a forecast of household application performance.

A separate bounded test on the legacy production host was interrupted by its I/O safety guard when measured I/O pressure exceeded the configured threshold. The test was stopped and temporary listeners were released; no processes were killed, resource settings changed, configurations modified or services restarted. This is a reason to retain the guard and investigate the underlying I/O contention, not to bypass the threshold or rerun an equivalent load test on production.

## What was accepted — and what was not

The saved laboratory evidence records successful candidate build verification, bounded application and streaming regression, JSON functional processing, and comparative prefilter characterization. The existing production Caddy executable and service were preserved during these laboratory checks.

The 24-hour detection-only production observation was scheduled to complete on January 1, 2027 at 11:31:38 America/Toronto. The retrieved records do not contain a final post-observation result, so this article does not claim that the observation passed or that production acceptance is complete.

Full-capacity validation, sustained streaming capacity, WebSocket frame security inspection, dedicated JSON attack-body equivalence, production application coverage and enforcement acceptance remain open in the available evidence. No broader enforcement rollout, blanket exclusion, raised request-body threshold or claim of full WAF coverage follows from these results.

## The lesson

Security engineering is not finished when a new binary starts or a scanner stops reporting a finding. The useful result is a controlled change with known scope, repeatable tests, visible telemetry and a clear list of what remains unknown.

This work is a good example of why I prefer staged acceptance over treating a successful build or laboratory regression as proof that a production control is effective.

## Evidence and publication checks

- Preparation and acceptance gates: [WAF expansion and Windows IDS/IPS preparation](https://github.com/scott-renny/darkstar-grc/blob/main/assessments/waf-windows-ids-ips-preparation-2026-12-31.md).
- Laboratory build, regression, streaming and prefilter evidence was preserved in dated local evidence directories on December 31, 2026.
- Before converting this draft into a published journal article, reconcile the January 1 production observation against the actual dated operational evidence. Do not infer a pass from the passage of time.
- Keep full-capacity validation, broader route coverage, dedicated JSON attack-body equivalence and enforcement acceptance marked open unless later evidence closes them.

*Public summary only. Raw production configuration, request data, logs, sensitive operational details and host identifiers are not included.*
