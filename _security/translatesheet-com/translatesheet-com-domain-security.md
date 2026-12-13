---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: translatesheet.com
  spf: false
hosts:
- cert_expires: Feb 17 22:21:34 2027 GMT
  host: translatesheet.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TranslateSheet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TranslateSheet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: TranslateSheet
provider_slug: translatesheet-com
slug: translatesheet-com-domain-security
source_filename: translatesheet-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: translatesheet.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 22:21:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: translatesheet.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/translatesheet-com/security/translatesheet-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Translation
- Software-as-a-Service
- Google Workspace
- GDPR
---
