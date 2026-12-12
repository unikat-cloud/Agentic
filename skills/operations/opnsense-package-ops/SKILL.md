---
name: opnsense-package-ops
description: Use when installing/upgrading OPNsense packages safely.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [opnsense, freebsd, pkg, upgrade]
    related_skills: [opnsense-haproxy, opnsense-caddy]
---

# OPNsense package changes

## When to Use
Use before any `pkg install`, `pkg upgrade` or package-name replacement on OPNsense, especially when the new package pulls a dependency such as a newer OpenSSL. Stops the dry-run from being treated as a formality.

- Run `pkg install -n <pkg>` first and read the FULL output, not just the tail. A new dependency (e.g. `openssl` replacing `openssl35`) can make the solver upgrade or reinstall dozens of unrelated packages (haproxy, unbound, ssh, php, sudo). If scope expands, stop and report instead of continuing silently.
- Before changing anything, `pkg fetch -y -o /tmp/<dir>` both the target and the currently installed package files so a rollback does not need network/repo state. Keep them for the session.
- Back up `/conf/config.xml`, plugin config under `/usr/local/etc/...`, `/etc/rc.conf.d/...`, sudoers fragments and any PSK material before a package-name switch.
- For name switches such as `zabbix74-agent` -> `zabbix8-agent`, stop the service, delete the old packages, then install the new ones. Both generations own identical paths; installing side by side and deleting later risks removing shared files.
- Verify after install: `service <name> start`, `sockstat -4 -l` (exactly one listener), `pkg info`, `pkg check -Ba`, config diff against backup, and application-level health (HTTP endpoints, DNS, listener ports). Treat `service <name> status` reporting "not running" as a hint, not proof, when a process and listener exist — check the socket and the application endpoint before calling the service down. Pre-existing `pkg check -Ba` checksum mismatches are not caused by the package switch; compare with the pre-change baseline instead of "fixing" unrelated packages.
- Always report unintended dependency changes explicitly. Never present a broad solver-driven upgrade as if it were part of the requested narrow change.
- When the firmware UI shows `(missing)` or `(misconfigured)`, diagnose the `<system><firmware><plugins>` CSV before removing or reinstalling anything; repair with `register.php`, not a hand edit — see `references/firmware-plugin-status.md`. A removed package can simply be a stale list entry.