---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: contextfort.ai
  spf: true
hosts:
- cert_expires: Mar 13 07:29:12 2027 GMT
  host: contextfort.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ContextFort Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ContextFort, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ContextFort
provider_slug: contextfort
slug: contextfort-domain-security
source_filename: contextfort-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: contextfort.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 07:29:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: contextfort.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/contextfort/security/contextfort-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Security
- Bot Detection
- Monitoring
- Software-as-a-Service
---
