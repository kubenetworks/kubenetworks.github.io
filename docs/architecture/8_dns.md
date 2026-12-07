---
sidebar_position: 8
---

# DNS architecture

As shown in the diagram below, the `kubevpn-traffic-manager` Pod has a built-in DNS server for domain name resolution.

When accessing cluster resources locally by domain name:

- The client sends a DNS query through the TUN data plane to the traffic manager.
- The server checks its response cache, then expands the original name with the configured search domains as needed.
- Expanded names are queried concurrently against the upstream DNS servers, and the first answer wins.

## DNS Forward Server

The DNS forward server is a component of the **single traffic-manager process** in the traffic-manager pod, listening on
port 53/UDP. It is started and supervised alongside the VPN and xDS/DHCP components rather than running as a separate
DNS container.

### Resolution Strategy

For each query (e.g., `my-svc`):

1. **Cache check**: a 10,000-entry LRU cache is keyed by `(name, qtype, qclass)` and stores the **full DNS response**,
   not just an FQDN mapping. Cached responses have their TTLs decremented by the time spent in cache. Positive answers
   expire at the record's minimum TTL (capped at 30 min); `NXDOMAIN`/`NODATA` are negatively cached for the SOA minimum
   (capped at 30 s); transient failures (`SERVFAIL`) are **not** cached.
2. **Single-flight**: concurrent identical misses are coalesced so only one upstream lookup runs.
3. **Search domain expansion**: if not cached, expand the name with all search domains:
   - `my-svc.` (bare name)
   - `my-svc.default.svc.cluster.local.`
   - `my-svc.svc.cluster.local.`
   - `my-svc.cluster.local.`
4. **Fan-out resolution**: for each expanded name × each upstream DNS server, send queries concurrently. The first
   successful response wins and the other in-flight branches are cancelled.
5. **Cache update**: store the winning response for future lookups.
6. **Response rewrite**: replace the expanded name with the original query name in answers before caching.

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
