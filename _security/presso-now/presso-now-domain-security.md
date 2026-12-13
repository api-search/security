---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: presso.now
  spf: true
hosts:
- cert_expires: Jan  6 10:15:05 2027 GMT
  host: presso.now
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Presso Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Presso, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Presso
provider_slug: presso-now
slug: presso-now-domain-security
source_filename: presso-now-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: presso.now\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 10:15:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: presso.now\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/presso-now/security/presso-now-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Marketing
- Artificial Intelligence
- Automation
- Commerce
---
