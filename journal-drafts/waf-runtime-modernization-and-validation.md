# WAF Runtime Modernization: Making Security Changes Without Losing the Application

**Proposed date:** December 31, 2026  
**Status:** Draft — publication requires a fresh check of the observation outcome and supporting test artifacts.

A web application firewall is only useful if it can inspect the traffic it is meant to protect without breaking the application around it. That became the central engineering problem in this round of work.

The work was not simply a matter of enabling more rules. It involved changing the application runtime and its supporting components, validating the replacement executable, and keeping the security change separate from the decision to expand inspection or enforce blocking.

## Start with the application, not the rule count

The environment has several different kinds of application traffic: ordinary pages, APIs, authentication flows, uploads, long-lived connections and streaming responses. Treating all of those paths as interchangeable would make a WAF rollout difficult to reason about.

The approach was to make a bounded change, test the application behavior that mattered, and retain a detection-only posture while evidence was collected. The production preparation record describes a remediated executable, five prior findings no longer reported by the pinned binary scanner, six local records matched centrally, and 20 HTTPS endpoints checked.

Those results are useful, but they are not a capacity test and they do not prove that every application route is covered. The same record explicitly leaves full capacity validation open.

## Keep runtime modernization and enforcement separate

The runtime work included a minimal JOSE dependency migration and attention to binary request processing and streaming behavior. Those are application-compatibility concerns as much as security concerns: a control that mishandles uploads, long-lived connections or response delivery can create an availability problem while appearing secure on paper.

The validation strategy therefore distinguishes:
- executable and dependency integrity;
- ordinary application behavior;
- authentication and API paths;
- binary and multipart processing;
- WebSocket and server-sent-event behavior;
- streaming and range responses;
- event delivery and payload handling;
- resource use under representative workloads.

A passing functional test suite is evidence for the cases it covers. It is not proof of sustained throughput, tail latency, resource headroom or complete application coverage.

## What was accepted — and what was not

At the December 31 preparation checkpoint, the production executable remediation and its bounded checks were recorded. A 24-hour observation period was still pending, and full capacity had not been validated. The correct next step was to preserve the detection-only pilot and review the observation evidence before proposing any expansion.

No broader enforcement rollout, blanket exclusion, raised request-body threshold or claim of full WAF coverage follows from this checkpoint. Any expansion requires representative route and workload testing, explicit resource and latency ceilings, evidence of expected event delivery, and a separately approved enforcement decision.

## The lesson

Security engineering is not finished when a new binary starts or a scanner stops reporting a finding. The useful result is a controlled change with known scope, repeatable tests, visible telemetry and a clear list of what remains unknown.

This work is a good example of why I prefer staged acceptance over treating a successful deployment as proof that the control is effective.

## Evidence and publication checks

- Preparation and acceptance gates: [WAF expansion and Windows IDS/IPS preparation](https://github.com/scott-renny/darkstar-grc/blob/main/assessments/waf-windows-ids-ips-preparation-2026-12-31.md).
- Before publication, reconcile the 24-hour observation outcome against the dated operational evidence.
- Confirm the final test counts and any performance measurements directly from the saved test artifacts. Do not publish unverified percentages or benchmark claims.
- Keep full-capacity validation, broader route coverage and enforcement acceptance marked open unless later evidence closes them.

*Public summary only. Raw production configuration, request data, logs and sensitive operational details are not included.*
