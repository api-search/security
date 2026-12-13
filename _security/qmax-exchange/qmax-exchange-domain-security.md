---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: qmax.exchange
  spf: true
hosts:
- cert_expires: Jan  4 19:20:54 2027 GMT
  host: qmax.exchange
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: QMax Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QMax, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: QMax
provider_slug: qmax-exchange
slug: qmax-exchange-domain-security
source_filename: qmax-exchange-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qmax.exchange\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 19:20:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: qmax.exchange\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qmax-exchange/security/qmax-exchange-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Finance
- Cryptocurrency
- DeFi
- Trading
- Liquidity
---
