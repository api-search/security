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
  domain: wrench.pro
  spf: true
hosts:
- cert_expires: Jan 30 07:44:23 2027 GMT
  host: wrench.pro
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Wrench.Pro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wrench.Pro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Wrench.Pro
provider_slug: wrench-pro
slug: wrench-pro-domain-security
source_filename: wrench-pro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wrench.pro\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 07:44:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: wrench.pro\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wrench-pro/security/wrench-pro-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Vehicles
- Data
- Maintenance
- Recall
---
