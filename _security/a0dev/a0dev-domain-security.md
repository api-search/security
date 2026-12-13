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
  domain: a0.dev
  spf: true
hosts:
- cert_expires: Feb 27 12:41:12 2027 GMT
  host: a0.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: a0.dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for a0.dev, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: a0.dev
provider_slug: a0dev
slug: a0dev-domain-security
source_filename: a0dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: a0.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 12:41:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: a0.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/a0dev/security/a0dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Mobile
- Artificial Intelligence
- App Builder
- Software-as-a-Service
---
