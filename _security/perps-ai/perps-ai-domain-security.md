---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: perps.ai
  spf: true
hosts:
- cert_expires: Jan 15 12:09:11 2027 GMT
  host: perps.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: perps.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for perps.ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: perps.ai
provider_slug: perps-ai
slug: perps-ai-domain-security
source_filename: perps-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: perps.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 12:09:11 2027 GMT\n  hsts: false\ndomains:\n- domain: perps.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/perps-ai/security/perps-ai-domain-security.yml
summary_line: TLSv1.3
tags:
- DeFi
- Hyperliquid
- Ecosystem
- Perpetual Futures
- Directory
---
