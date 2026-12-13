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
  domain: waiter24.ai
  spf: true
hosts:
- cert_expires: Feb  2 16:57:56 2027 GMT
  host: waiter24.ai
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Waiter24.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Waiter24.ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Waiter24.ai
provider_slug: waiter24-ai
slug: waiter24-ai-domain-security
source_filename: waiter24-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: waiter24.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 16:57:56 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: waiter24.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/waiter24-ai/security/waiter24-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Chatbot
- QR Menu
- Restaurant ordering
- Integration
- Analytics
---
