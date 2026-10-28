# Verification

Commands with the expected output, then the measured results.

## Per-subsystem

```rsc
/certificate print where trusted=yes
#   expect: "SSL.com TLS ECC Root CA 2022", trusted=yes

/ip dns print
#   expect (0.2.0 defaults): servers=1.1.1.1,1.0.0.1;
#           use-doh-server=https://cloudflare-dns.com/dns-query; verify-doh-cert=yes

/ip dns static print where comment~"DoH bootstrap"
#   expect: two addresses for the primary host, two for dns.google

/system clock print          # expect the current date
/system ntp client print     # expect status: synchronized

/ip firewall nat print where comment~"force DNS"
/ip firewall filter print where comment~"DNS"

/ip dns cache flush
:put [:resolve example.com]  # 104.20.x / 172.66.x = real
                             # 8.6.112.0 / 8.47.69.0 = stub pair (Troubleshooting)
:put [:resolve pornhub.com]  # filtering: 0.0.0.0; standard: a real IP

/tool fetch url="https://cloudflare-dns.com/dns-query?name=example.com&type=A" \
    http-header-field="accept: application/dns-json" dst-path="doh.json" mode=https
#   expect: code 200 and "Status":0 inside doh.json

/log print where message~"DNS monitor"
```

## Failover checklist

Reset the state globals before a test so the transition is logged again:

```rsc
:global DNSMonitorState; :set DNSMonitorState ""
:global DNSFailoverAttempts; :set DNSFailoverAttempts 0
```

| # | Scenario | Setup | Expected |
|---|---|---|---|
| 1 | normal | DoH configured, real answers | `answers look sane` once |
| 2 | stub pair | resolver returns `8.6.112.0`/`8.47.69.0` | state `stub`, one warning, **no** failover |
| 3 | primary down | `use-doh-server="https://192.0.2.1/dns-query"`, flush, run | `primary DoH unreachable`, then `switched to fallback DoH …`, endpoint = fallback |
| 4 | both down | also set the fallback to `https://192.0.2.2/dns-query` | `both endpoints unreachable — keeping the current configuration` |
| 5 | fallback broken CA | fallback host without a trusted CA | `fallback DoH did not resolve either — rolled back` |
| 6 | recovery | restore the real primary, run | `primary DoH answers again — switched back` |
| 7 | wrong clock | set the year back, run | `clock looks wrong …`, nothing else |
| 8 | CAPsMAN clients | rejoin a client | client uses the router and resolves |

Restore afterwards:

```rsc
/ip dns set use-doh-server="https://cloudflare-dns.com/dns-query" verify-doh-cert=yes
/ip dns cache flush
```

## Measured results

### 0.2.0 — RouterOS 7.23.1 (hAP ax²), 2026-10-26

| Check | Observed |
|---|---|
| import | `Script file loaded and executed successfully`; script + scheduler created |
| scheduler policy | `policy=read,write,policy,test` |
| JSON probe | `code 200`, 251-byte body, `"Status":0` located by `:find` |
| content check | `answers look sane (N of 3)` / `answers are the stub pair …` |
| failover | switched to fallback, `example.com -> 8.6.112.0`, endpoint = fallback |
| rollback | both endpoints dead → configuration untouched |
| clock guard | wrong year → explicit message, no further action |
| Quad9 JSON | `DoH unable to decode BASE64-URL` — not probeable |

### 0.1.0 baseline — 2026-10-22, RouterOS 7.23.1 / 7.24.5

| Check | Observed |
|---|---|
| CA import | 118 CAs imported; `trusted=yes` set |
| CA required | without it: `failure: dns server failure` |
| builtin store parameter | `builtin-trust-anchors` → `bad parameter`; the real one is `builtin-trust-store` |
| `:resolve server=` | supported |
| `:resolve timeout=` | `bad parameter timeout` |
| DoH resolve | `:resolve example.com` → `8.6.112.0` / `8.47.69.0`, recorded then as "real IP" — it is the stub pair |

## Fleet check (2026-10-26)

Six devices, RouterOS 7.23.1 / 7.24.5:

| Device | device-mode | Result |
|---|---|---|
| office gateway (Chateau PRO ax) | advanced | monitor installed, one `stub` warning, VPN untouched |
| AP (cAP ax) | advanced | installed, one `stub` warning |
| test box (hAP ax²) | advanced | installed, failover and rollback exercised |
| branch A | advanced | installed, tunnel to the gateway 3 ms |
| branch B | **home** | **not installed**: `fetch` and `scheduler` are blocked by device-mode |
| branch C | advanced | installed |

Per-model `device-mode` is recorded in the compatibility table of `README.md` —
that table is the reference, and this one only records what the field run met.

All monitored devices reported the stub pair for the canaries at the time of
installation — the reason this release exists.
