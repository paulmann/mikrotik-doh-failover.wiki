# Health monitor

`05-dns-health-monitor.rsc` creates one script and one scheduler entry. It runs
every 3 minutes, keeps its state in two globals and logs **only on transitions**,
so a broken resolver does not flood the log.

## What it measures (two independent things)

1. **Are the answers usable?** Three canaries are resolved through the live
   resolver and judged by content: empty, `0.0.0.0` and the stub pair
   `8.6.112.0`/`8.47.69.0` count as unusable.
2. **Does each endpoint answer?** Both endpoints are probed with `/tool fetch`
   against their DNS-JSON API (`"Status":0` in the body). This does not touch
   `/ip dns` — v1 flipped `use-doh-server` to test it, which took the LAN off DoH
   on every check.

Before either: the **clock**. A wrong date makes `verify-doh-cert` impossible;
the script says so and stops, instead of reporting "DoH down" forever.

## States

| State | Condition | Action | Log |
|---|---|---|---|
| `healthy` | at least one canary returns a real address | if on the fallback — switch back to primary, reset attempts | `info` / `warning` |
| `stub` | answers are the stub pair | nothing: a second endpoint returns the same pair | `warning` once |
| `dead` | no usable answers, but the endpoint answers | flush cache, re-check next run | `warning` once |
| `failoverB` | primary unreachable, fallback probed OK, switch verified | stay; try to come home each run | `warning` once |
| `dead` (both) | neither endpoint reachable | keep the current configuration | `error` once |

## Failover is verified and reversible

1. The fallback is probed **before** the switch — a broken fallback never takes
   the LAN down.
2. The switch is applied, then verified by resolving `example.com`.
3. If it does not resolve, the primary is restored and the log names the likely
   cause (missing CA for the fallback host).
4. At most `maxAttempts` (3) attempts per outage; the router is never left parked
   on a dead endpoint.

## Test it in five minutes

```rsc
# 1. simulate a dead primary
/ip dns set use-doh-server="https://192.0.2.1/dns-query"
/ip dns cache flush
:global DNSMonitorState; :set DNSMonitorState ""
:global DNSFailoverAttempts; :set DNSFailoverAttempts 0
/system script run DNS_HealthMonitor_Failover
:delay 6s
/ip dns print                     # expect: use-doh-server = your fallback
/log print where message~"DNS monitor"

# 2. restore
/ip dns set use-doh-server="https://family.cloudflare-dns.com/dns-query" verify-doh-cert=yes
/ip dns cache flush
:global DNSMonitorState; :set DNSMonitorState ""
/system script run DNS_HealthMonitor_Failover
```

Other cases: both endpoints dead (`https://192.0.2.1` and `https://192.0.2.2`) →
"both endpoints unreachable — keeping the current configuration"; wrong year in
`/system clock` → clock message and nothing else.

## Log lines you will actually see

```
DNS monitor: answers look sane (3 of 3)
DNS monitor: answers are the stub pair — example.com=8.47.69.0 (stub pair); …
DNS monitor: primary DoH unreachable (unreachable) — …
DNS monitor: switched to fallback DoH (https://dns.google/dns-query), example.com -> 104.20.23.154
DNS monitor: fallback DoH did not resolve either — rolled back to the primary endpoint; check the CA for the fallback host
DNS monitor: both endpoints unreachable (primary unreachable, fallback unreachable) — keeping the current configuration
DNS monitor: clock looks wrong (2026-10-26) — certificate validation cannot succeed; enable NTP
DNS monitor: primary DoH answers again — switched back from the fallback
```

## Manual run and state reset

```rsc
/system script run DNS_HealthMonitor_Failover
:global DNSMonitorState; :set DNSMonitorState ""
:global DNSFailoverAttempts; :set DNSFailoverAttempts 0
```

The old `DNSCurrentMode` global from 0.1.0 is unused and can be unset.
