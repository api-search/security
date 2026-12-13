---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: spliteo.app
  spf: true
hosts:
- cert_expires: Jan 19 07:42:56 2027 GMT
  host: spliteo.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Spliteo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spliteo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Spliteo
provider_slug: spliteo-app
slug: spliteo-app-domain-security
source_filename: spliteo-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spliteo.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 07:42:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: spliteo.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spliteo-app/security/spliteo-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fintech
- Expense Management
- Personal Finance
- Budgeting
- AI Assistant
- Free App
---
