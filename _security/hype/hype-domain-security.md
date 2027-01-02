---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: hype.meme
  spf: false
hosts:
- cert_expires: Feb 27 22:40:23 2027 GMT
  host: www.hype.meme
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hype Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hype, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Hype
provider_slug: hype
slug: hype-domain-security
source_filename: hype-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hype.meme\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 22:40:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: hype.meme\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hype/security/hype-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Cryptocurrency
- Trading
- Onchain
- Meme Coins
- Wallet Tracking
- Perpetual Futures
- Mobile App
---
