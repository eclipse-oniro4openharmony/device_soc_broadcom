# Security Policy

This project follows the Eclipse Foundation Vulnerability Reporting Policy:

* https://www.eclipse.org/security/

## Reporting a Vulnerability

Please report vulnerabilities that are not yet publicly disclosed by email to
the Eclipse Foundation Security Team at security@eclipse-foundation.org. Do
NOT open a public GitHub issue for an undisclosed vulnerability.

## Scope

This repository contains the Broadcom SoC adaptation (BCM2711) for the Raspberry Pi targets, including the prebuilt userspace graphics driver stack. Please report here only vulnerabilities in content authored by this
project:

* Vulnerabilities in upstream OpenHarmony components (the
  `eclipse-oniro-mirrors` repositories) should be reported to the upstream
  OpenAtom OpenHarmony project.
* Vulnerabilities in the Linux kernel should be reported upstream
  (see https://docs.kernel.org/process/security-bugs.html).
* Vulnerabilities in third-party vendor binaries fetched at build time (e.g.
  Halium / vendor blobs) should be reported to their respective vendors.
* Vulnerabilities in the prebuilt Mesa graphics libraries under
  `bcm2711/hardware/gpu/` should be reported to the Mesa project at
  https://docs.mesa3d.org/ .

## Supported Versions

Only the most recent release branch (`OpenHarmony-6.1-LTS`) is supported with security
updates. Older release branches are not maintained.
