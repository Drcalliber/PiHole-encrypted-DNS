# Pi-hole with Encrypted DNS on a Raspberry Pi 5

Network-wide ad and tracker blocking for my home network with DNS lookups encrypted before they leave the house.

> Addresses in this document are examples, not my live configuration.

## Overview

Devices on my network send DNS queries to Pi-hole. Pi-hole drops queries for blocked domains and passes the rest to dnscrypt-proxy, which sends them to Cloudflare using DNS over HTTPS (DoH).

```mermaid
flowchart LR
    A[Home devices] -->|DNS, port 53| B[Pi-hole]
    B -->|127.0.0.1:5053| C[dnscrypt-proxy]
    C -->|DNS over HTTPS| D[Cloudflare]
```

## Goals

- Block ads and trackers for every device without installing software on each one
- Block telemetry services from collecting background data
- Block known malicious domains: Malware, Cryptominers, Phishing, Trojans, etc.
- Keep my internet provider from reading DNS queries
- Support both IPv4 and IPv6
- Learn DNS, Linux services, and network troubleshooting by running them

## Hardware and software

| Component | Used for |
|---|---|
| Raspberry Pi 5 (8 GB) | Always-on host |
| Raspberry Pi OS | Operating system |
| Pi-hole v6 | DNS filtering and dashboard |
| dnscrypt-proxy | Encrypted upstream DNS |
| Cloudflare | Upstream resolver |

## Configuration

### dnscrypt-proxy

In `dnscrypt-proxy.toml` the listen address is left empty because systemd provides the socket:

```toml
listen_addresses = []
server_names = ['cloudflare', 'cloudflare-ipv6']
```

The systemd socket is overridden to use port 5053, since Pi-hole already uses port 53:

```ini
[Socket]
ListenStream=
ListenDatagram=
ListenStream=127.0.0.1:5053
ListenDatagram=127.0.0.1:5053
```

The empty lines clear the packaged defaults before the new values are set.

### Pi-hole

The only upstream DNS server is the local proxy:

```
127.0.0.1#5053
```

### Addressing

The Pi has a fixed IPv4 address and a static IPv6 unique local address (ULA), so clients can always find it.

| Type | Example |
|---|---|
| IPv4 | `192.168.1.53` |
| IPv6 ULA | `fd00:1234:5678:1::53` |

## Verification

Query the encrypted proxy directly from the Pi:

```bash
dig @127.0.0.1 -p 5053 example.com
```

Query Pi-hole for a domain on the blocklist from another device. A blocked domain returns `0.0.0.0`:

```bash
nslookup doubleclick.net 192.168.1.53
```

Confirm which services are listening on the DNS ports:

```bash
sudo ss -tulpn | grep -E ':53|:5053'
```

## Problems I solved

### cloudflared no longer worked as a DNS proxy

**Problem:** I first planned to use `cloudflared`, but its `proxy-dns` feature had been removed.

**Fix:** I switched to dnscrypt-proxy, which supports DoH.

### dnscrypt-proxy conflicted with its systemd socket

**Problem:** The service and its systemd socket both tried to control the listening address, so it would not start correctly on port 5053.

**Fix:** I unmasked the socket, moved it to port 5053 with an override, and emptied `listen_addresses` so only systemd manages the port.

### IPv6 address was set, but IPv6 did not work

**Problem:** After I assigned a static ULA, the Pi had no default IPv6 route.

**Fix:** I set the connection's IPv6 method back to `auto`. The Pi kept its static ULA and also got a public address and default route from the router.

## What I learned

- How a DNS query travels from a device to a public resolver
- How systemd socket activation differs from a service opening its own port
- The difference between a ULA and a global IPv6 address, and why a default route matters
- How to use `dig`, `ss` and service logs to find which layer is failing

## Maintenance

```bash
sudo apt update && sudo apt full-upgrade -y
pihole -up
```
