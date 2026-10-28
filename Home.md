# mikrotik-doh-failover — wiki

One **verified** DoH upstream for RouterOS, a second DoH endpoint as failover,
and a health check that judges answers by content — not by "did an IP come back".

Current version: **0.2.0** (2026-10-26). Verified on RouterOS **7.23.1** and
**7.24.5** — those are the only two versions recorded in the repository's
verification notes. This wiki is a second copy of `README.md` and `docs/`: when
they disagree, the repository wins.

## Start here

| Page | What it answers |
|---|---|
| [How it works — full flowchart](Flow) | seven Mermaid diagrams: components, install order, query path, monitor algorithm, states, failover in time, diagnosis |
| [Getting started](Getting-Started) | what to upload, in which order, and what will break if you skip a step |
| [Configuration](Configuration) | every tunable: endpoints, probes, filtering, bootstrap, CAPsMAN |
| [Health monitor](Health-Monitor) | states, failover, rollback, how to test it in five minutes |
| [Troubleshooting](Troubleshooting) | the failures seen in the field, including "sites do not open but DNS is fine" |
| [Verification](Verification) | commands with expected output, and the measured results |
| [Upgrading from 0.1.0](Upgrading) | what changed and what to re-import |
| [Monitoring the fleet in Zabbix](Monitoring) | DoH and VPN state from every router, triggers, service tree |

Repository: <https://github.com/paulmann/mikrotik-doh-failover> ·
Release: <https://github.com/paulmann/mikrotik-doh-failover/releases/tag/v0.2.0>

## What 0.2.0 changed, in one screen

1. **Default upstream is the standard resolver** (`cloudflare-dns.com`,
   1.1.1.1/1.0.0.1), not Family. Filtering is an explicit opt-in.
2. **Failover is DoH → DoH.** Plain DNS is bootstrap only, never a working
   fallback — measured plain answers are substituted on the path.
3. **The check judges answers.** Empty, `0.0.0.0` and the stub pair
   `8.6.112.0`/`8.47.69.0` are unusable; v1 accepted any valid IP.
4. **The check does not disturb the resolver.** Both endpoints are probed with
   `/tool fetch` against their DNS-JSON API.
5. **Failover is verified and reversible** — the fallback is probed before the
   switch, verified after it, and rolled back if it does not resolve.
6. **Clock guard** — a wrong date makes `verify-doh-cert` impossible and is now
   reported as such.
7. **Narrow scheduler policy** (`read,write,policy,test`).

## The finding behind the release

A branch site stopped opening CDN pages. The router was healthy: DoH answered
`Status:0`, a valid A record came back. The address was
**`8.6.112.0` / `8.47.69.0`** — a pair Cloudflare really serves, but with no path
from some providers. Where the path is missing, every name that resolves to the
pair stops working, whichever Cloudflare endpoint you choose.

Details, measurements and the three fixes that actually work:
[Troubleshooting → "Sites do not open while the resolver looks healthy"](Troubleshooting#sites-do-not-open-while-the-resolver-looks-healthy).

## Quick start

```rsc
# 1. Upload certs/cloudflare-doh-ca.crt to the router (Files), then:
/import file-name=00-install-ca.rsc
/import file-name=01-configure-doh.rsc
/import file-name=02-security-policies.rsc
/import file-name=05-dns-health-monitor.rsc

# 2. Check
/ip dns cache flush
:put [:resolve example.com]     # 104.20.x / 172.66.x = real
                                # 8.6.112.0 / 8.47.69.0 = stub pair (see Troubleshooting)
/log print where message~"DNS monitor"
```
