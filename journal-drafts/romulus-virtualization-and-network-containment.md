# Building ROMULUS: A Controlled Virtualization Platform, Not an Unrestricted Lab

**Proposed date:** December 31, 2026–January 1, 2027  
**Status:** Draft — scoped foundation acceptance recorded; recovery and broader containment gates remain open.

I wanted to revisit virtualization on the engineering workstation, but I did not want to treat a working hypervisor as a secure lab by default. The difficult part was not starting virtual machines. It was defining what they could reach, when they could start, how policy changes would be detected, and how the host would remain protected.

That work became ROMULUS: a reusable KVM/QEMU and libvirt platform for approved, supervised engineering workloads. It is not the same project as the future ARES cyber range, and it is not an unrestricted adversary environment.

## Establish the host boundary first

The initial engineering work recorded the host's virtualization capabilities, KVM access, libvirt services and sockets, Secure Boot, AppArmor and the relevant libvirt security profiles. The default libvirt network was not repurposed for the new environment. A dedicated virtual network was defined instead.

The design deliberately avoids a gateway, NAT, DHCP, external bridge or internet path for the approved guests. Host and guest boundaries are enforced with scoped network policy rather than by assuming that a private virtual subnet is isolated on its own.

## Validate behavior, not just configuration

The commissioning record describes disposable guests used to test actual dual-stack internal connectivity, selected guest-to-host boundaries, supervised startup, runtime policy-drift response and unexpected interface detection. Separate network-namespace tests exercised cross-network forwarding denial.

The evidence also records corrections made during testing. Firewall object ordering changed as libvirt created runtime rules, so comparisons had to distinguish policy rules from dynamic handles and counters. An early startup hook correctly rejected an invalid guest but also rejected a compliant one; the helper was simplified rather than broadening permissions. An IPv6 assertion initially checked the wrong firewall layer, and the test was corrected to inspect the relevant IP-layer counter.

These are not cosmetic details. They are the difference between a test that appears to pass and one that measures the intended boundary.

## Acceptance is deliberately restricted

The January 1 commissioning record reports 17 of 17 stopped-state assurance checks passed, along with the scoped guest and network tests. The accepted scope is restricted supervised trusted workloads, subject to fresh per-session checks and approval.

That does not establish unrestricted containment or protection against privileged host compromise. Complete live policy removal while guests are running, host cold-start restoration, independent backup restoration and Windows guest provisioning remain open. No hostile workloads or real malware are authorized by this acceptance.

## Why the rollback and stop conditions matter

A lab can create risk for the workstation that hosts it. During the earlier containment staging, interface-reference differences were identified and the proposed policy was removed rather than left in place without acceptance. That was the right outcome: a rollback is not a failure of engineering; it is evidence that the stop condition worked.

The broader lesson is that virtualization security depends on lifecycle controls as much as network rules: authorization before startup, runtime supervision, policy integrity, controlled shutdown, recovery planning and repeatable evidence.

## Evidence

- [ROMULUS commissioning and control validation](https://github.com/scott-renny/darkstar-romulus/blob/main/docs/commissioning.md)
- [ROMULUS network design](https://github.com/scott-renny/darkstar-romulus/blob/main/docs/networking.md)
- [ROMULUS project overview](https://github.com/scott-renny/darkstar-romulus)

*This article describes the restricted foundation acceptance recorded on January 1, 2027. It does not claim independent recovery, cold-start acceptance, Windows guest commissioning or unrestricted containment.*
