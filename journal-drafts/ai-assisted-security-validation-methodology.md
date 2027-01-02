# Planning AI-Assisted Security Validation Without Handing Production the Keys

**Proposed date:** December 31, 2026  
**Status:** Planning and methodology — no autonomous pentesting controller or AI-driven production remediation deployed.

As the environment became more complex, I wanted a way to validate security posture across systems instead of relying on individual hardening tasks and assuming they added up to a secure environment.

The first decision was that an AI-assisted testing program should not become an excuse to give an automated agent unrestricted access to production.

## Start with an operator-controlled baseline

The initial approach is deliberately manual and bounded. Until the dedicated automation host is commissioned, assessments can be run by an operator from an isolated Kali testing environment. The test scope, target, timing, expected impact and stop conditions must be explicit before testing begins.

Existing Wazuh/SCA and Suricata telemetry provide defensive evidence. They help answer whether a controlled test was visible to the monitoring environment, but the presence of an alert alone does not prove that a control is effective or that the entire environment has been assessed.

## Use the right tool for the question

The proposed approach is layered rather than built around one autonomous product:

- host configuration assessment for baseline and benchmark gaps;
- vulnerability scanning for exposed services and known weaknesses;
- manual network and host-path validation from an isolated testing environment;
- application and API testing where those services are in scope;
- defensive telemetry review to compare expected and observed detection.

AI may assist with organizing findings, explaining evidence and identifying follow-up questions. It does not authorize testing, change security rules, execute remediation or determine that a finding is closed.

## Keep the safety boundary explicit

The environment's production systems remain production until a replacement has been commissioned and accepted. That means no autonomous controller on the legacy production server, no dependency on the not-yet-commissioned automation host, and no uncontrolled testing against household or third-party systems.

The assessment should preserve a human decision point before consequential actions. Findings need evidence, scope, confidence and limitations. A tool's output is a lead to investigate, not proof.

## What happens next

The first milestone is a repeatable baseline after the current hardening work has been reconciled. Reassessment should follow material security changes and occur periodically. The scope should expand only when isolation, recovery, authorization and telemetry have been demonstrated.

This is a program design, not a completed penetration test or a claim that an AI security platform is operational. The point is to make future testing more consistent without surrendering control of production systems.

## Related engineering record

- [AI-assisted SOC and validation direction](https://github.com/scott-renny/darkstar-labs/blob/main/docs/ai-assisted-soc.md)
- [DARKSTAR assurance review](https://github.com/scott-renny/darkstar-grc/blob/main/assessments/assurance-review-2026-12-31.md)

*No live penetration test results, autonomous testing capability or production remediation are claimed in this article.*
