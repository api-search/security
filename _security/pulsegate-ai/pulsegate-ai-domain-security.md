---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: pulsegate.ai
  spf: true
hosts:
- cert_expires: Feb  7 16:15:53 2027 GMT
  host: pulsegate.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  7 16:15:53 2027 GMT
  host: www.pulsegate.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PulseGate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PulseGate, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PulseGate
provider_slug: pulsegate-ai
slug: pulsegate-ai-domain-security
source_filename: pulsegate-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pulsegate.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 16:15:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.pulsegate.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 16:15:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pulsegate.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pulsegate-ai/security/pulsegate-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Software
- Index
- Artificial Intelligence
- Analytics
- Global
---
