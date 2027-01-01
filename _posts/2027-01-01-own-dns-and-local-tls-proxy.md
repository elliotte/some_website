---
layout: post
title:  "Run your own DNS and MiTM your own TLS: a local proxy setup"
date:   2027-01-01
categories: security privacy networking technology
video: false
---

From a Hacker News thread about Cloudflare. HN user 1vuio0pswjnm7 says Cloudflare is effectively a man-in-the-middle: it can read and rewrite response bodies (it could strip a `<meta>` CSP tag, for example), yet hardly anyone objects. Their answer is to take that control back on their own machine.

![Hacker News comment describing a local DNS and TLS forward proxy setup]({{ site.baseurl }}/assets/images/2027-01-01-local-dns-tls-proxy.png)

## The idea

> "I operate own DNS (including own custom root.zone) and I MiTM own TLS traffic with a localhost forward proxy. With this setup I get r/w access to response bodies, I add a CSP as an HTTP response header, and a long list of other traffic manipulation. There is no tracking, ads, telemetry, etc. Nothing leaves the computer unless I allow it."

Letting Cloudflare run your DNS and route your traffic through its proxies gives Cloudflare the control. Running both yourself gives it to you.

## Basic configuration

1. **Local DNS → local proxy.** Point DNS at the proxy's local listening address (#1), for example with a wildcard record in a zone file, so every name resolves to the proxy.
2. **Proxy terminates TLS and "does stuff".** The proxy decrypts the traffic, rewrites it however you like, then forwards it to a second proxy listener: a UNIX socket or local address (#2).
3. **Out to the internet.** Once it's done, the proxy re-encrypts the traffic and sends it out to the internet.

The "do stuff" step is personal: blocking trackers, ads and telemetry, adding CSP headers, rewriting pages, allowlisting what's allowed to leave the machine. The possibilities are almost endless.

## Details worth noting

- **No piecemeal DNS lookups.** Most A records rarely change, so they pull bulk DNS data from several sources now and then and load it into the proxy's memory. A request either goes straight to the proxy's IP or makes one local lookup that returns the proxy's address. Nothing queries remote DNS.
- **Start simple.** They first tested terminating and re-encrypting TLS with `socat`, then moved to `haproxy`.
- **Performance.** It's a small home LAN and one personal computer, not a CDN, so decrypting and re-encrypting doesn't noticeably slow things down.
- **Same trick as the big players.** Cloudflare decrypts and re-encrypts other people's traffic, and large companies do it on their LANs. Doing it to your own traffic is just the same idea at home.
- They rarely use a graphical browser, and say their configs have grown far longer and more complicated than any example they've seen online, after years of use.

## Tools to try it with

- `unbound` or `dnsmasq` for the local resolver and wildcard zone
- `socat` for a first proof of concept
- `haproxy` or `mitmproxy` for TLS termination and rewriting, with a local CA added to your trust store
