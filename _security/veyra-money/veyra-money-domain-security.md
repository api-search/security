---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: veyra.money
  spf: true
hosts:
- cert_expires: Jan  7 09:30:42 2027 GMT
  host: veyra.money
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Veyra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Veyra, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Veyra
provider_slug: veyra-money
slug: veyra-money-domain-security
source_filename: veyra-money-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: veyra.money\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 09:30:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: veyra.money\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/veyra-money/security/veyra-money-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- AI Agents
- Spend Limits
---
