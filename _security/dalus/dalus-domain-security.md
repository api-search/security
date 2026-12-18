---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: dalus.io
  spf: true
hosts:
- cert_expires: Feb  9 18:25:56 2027 GMT
  host: dalus.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 27 17:30:13 2027 GMT
  host: app.dalus.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Dalus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dalus, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Dalus
provider_slug: dalus
slug: dalus-domain-security
source_filename: dalus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dalus.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 18:25:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.dalus.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 17:30:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: dalus.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dalus/security/dalus-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Model-Based Systems Engineering
- MBSE
- Systems Engineering
- Requirements Management
- Aerospace
- Defense
- Artificial Intelligence
---
