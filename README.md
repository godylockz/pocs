# PoCs & research

Public proof-of-concepts and security research maintained by godylockz.
Code, requirements, and attribution live in the linked repositories.
Some projects adapt prior research; inclusion here does not claim original discovery.

## Proof-of-concepts

Hack The Box names are representative lab references, not vendor
affected-product lists. See each project's README for setup, usage, and limits,
and the vendor advisory for affected products and updates.

| Project | Scope | Representative lab |
| --- | --- | --- |
| [NemesIIS — CVE-2026-142748](https://github.com/godylockz/CVE-2026-142748) | Pre-authentication code execution in IIS with classic ASP.NET Framework; active nonce-bound check and command proof. | HTB [DarkTrust](https://app.hackthebox.com/machines/1029) |
| [IIS2Bleed — CVE-2026-145705](https://github.com/godylockz/CVE-2026-145705) | HTTP/2 range over-read, machineKey recovery, and explicit legacy ViewState command test. | HTB [DarkTrust](https://app.hackthebox.com/machines/1029) |
| [TrustFall — CVE-2026-88235](https://github.com/godylockz/CVE-2026-88235) | Interactive CBS privilege-boundary check and protected file copy. | HTB [DarkTrust](https://app.hackthebox.com/machines/1029) |
| [PHP2Shell — CVE-2026-109618 / CVE-2026-109619](https://github.com/godylockz/CVE-2026-109618-109619) | PHP memory corruption and stale request state; reproducible labs and RCE profiles tied to specific mod_php and PHP-FPM builds and configurations. | Bundled mod_php and PHP-FPM labs |
| [Craft CMS — CVE-2026-92592](https://github.com/godylockz/CVE-2026-92592) | Authenticated RCE through signed-cookie reuse and Twig rendering; requires a Control Panel account without active 2FA. | HTB [Layover](https://app.hackthebox.com/machines/984) |
| [Craft CMS — CVE-2025-32432](https://github.com/godylockz/CVE-2025-32432) | Unauthenticated RCE through attacker-controlled asset-transform configuration and a Yii behavior gadget, with session-file and nginx-log inclusion methods. | HTB [Orion](https://app.hackthebox.com/machines/Orion) |
| [Gogs — CVE-2025-8110](https://github.com/godylockz/CVE-2025-8110) | Authenticated repository-content API writes through symlinks with the Gogs service account's permissions. | HTB [Silentium](https://app.hackthebox.com/machines/867) |
| [Zabbix — CVE-2024-42327](https://github.com/godylockz/CVE-2024-42327) | Privilege escalation to remote code execution. | HTB [Unrested](https://app.hackthebox.com/machines/Unrested) |
| [Havoc — CVE-2024-41570](https://github.com/godylockz/CVE-2024-41570) | Adapted SSRF-to-RCE chain; the command-injection step requires valid teamserver credentials. | HTB [Backfire](https://www.hackthebox.com/machines/Backfire) |
| [Jenkins — CVE-2024-23897](https://github.com/godylockz/CVE-2024-23897) | Arbitrary file read through the Jenkins CLI. | HTB [Builder](https://app.hackthebox.com/machines/591) |
| [Ghost — CVE-2023-40028](https://github.com/godylockz/CVE-2023-40028) | Arbitrary file-read proof-of-concept for Ghost CMS. | HTB [LinkVortex](https://www.hackthebox.com/machines/linkvortex) |
| [LimeSurvey — CVE-2021-44967](https://github.com/godylockz/CVE-2021-44967) | Authenticated remote code execution. | HTB [Heal](https://app.hackthebox.com/machines/640) |

## Shared tooling

| Project | Scope |
| --- | --- |
| [Ares](https://github.com/godylockz/ares) | Reusable .NET Framework callback relays; consumers pin tested commits. |

This index pins each submodule to a specific commit. Dependabot proposes newer
commits; update a consumer's Ares pin only after its tests pass.

Use these projects only on systems you own or are authorized to test.
Check each repository for prerequisites and evidence limits.

## License

This index is available under the [MIT License](LICENSE). Each linked project
is governed by the license in its own repository.
