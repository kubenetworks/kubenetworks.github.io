---
sidebar_position: 8
---

# DNS architecture

As shown in the diagram below, the `kubevpn-traffic-manager` Pod has a built-in DNS server for domain name resolution.

When accessing cluster resources locally by domain name:

- The client sends a DNS query through the TUN data plane to the traffic manager.
- The server checks its response cache, then expands the original name with the configured search domains as needed.
- Expanded names are queried concurrently against the upstream DNS servers, and the first response containing answer
  records (the first positive answer) wins.
- An `NXDOMAIN`/`NODATA` response does not cancel other expansions; a negative response is returned and cached only
  after all branches finish without a positive answer.

## DNS Forward Server

The DNS forward server is a component of the **single traffic-manager process** in the traffic-manager pod, listening on
port 53/UDP. It is started and supervised alongside the VPN and xDS/DHCP components rather than running as a separate
DNS container.

### Resolution Strategy

For each query (e.g., `my-svc`):

1. **Cache check**: a 10,000-entry LRU cache is keyed by `(name, qtype, qclass)` and stores the **full DNS response**,
   not just an FQDN mapping. Cached responses have their TTLs decremented by the time spent in cache. Positive answers
   expire at the record's minimum TTL (capped at 30 min). A `SERVFAIL` synthesized when no upstream responded has TTL 0
   and is **not** cached. In contrast, an upstream response with an empty answer section—including an upstream
   `SERVFAIL`—can be retained as the final negative response; it uses the SOA minimum capped at 30 s, or the default
   30 s when no SOA exists.
2. **Single-flight**: concurrent identical misses are coalesced so only one upstream lookup runs.
3. **Search domain expansion**: if not cached, expand the name with all search domains:
   - `my-svc.` (bare name)
   - `my-svc.default.svc.cluster.local.`
   - `my-svc.svc.cluster.local.`
   - `my-svc.cluster.local.`
4. **Fan-out resolution**: for each expanded name × each upstream DNS server, send queries concurrently. The first
   response containing answer records wins and cancels the other in-flight branches.
5. **Response rewrite**: replace the expanded name with the original query name in the winning response.
6. **Cache update**: cache the rewritten positive entry. Empty upstream responses do not cancel other expansions. If
   every branch finishes without a positive answer, retain the last empty upstream response and return it through the
   negative-entry path, preserving its response code (`NXDOMAIN`, `NODATA`, or `SERVFAIL`). Cache it for the SOA minimum
   capped at 30 s, or for the default 30 s when no SOA exists. Only the synthesized no-upstream-response `SERVFAIL`
   bypasses caching with TTL 0.

## Client-Side DNS Setup

Platform-specific DNS configuration:

- **Linux**: split DNS through systemd-resolved (preferred) or the tailscale DNS configurator. There is **no
  `/etc/resolv.conf` fallback**—on a host with no split-capable DNS manager, setup logs a warning and returns without
  touching the global resolver (KubeVPN never writes `/etc/resolv.conf`).
- **macOS**: `/etc/resolver/` per-domain resolver files, with common public TLDs filtered out.
- **Windows**: best-effort `LUID.SetDNS` on the TUN interface, with IPv4 and IPv6 programmed independently and a `netsh`
  fallback. DNS programming failures are degraded rather than aborting an already established connection.

Additionally, `/etc/hosts` entries are added for services (service.name -> ClusterIP) to support short-name resolution.
These entries are **push-driven from the traffic manager**: the manager discovers services and streams them to the client
over `WatchNamespaceRoutes` (see [Connect mode](2_connect.md)), which feeds them to the DNS config—the client no longer
runs its own service informer. Hosts entries also provide the documented fallback when split-DNS setup is unavailable.

![dns.svg](img/dns.svg)
