---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: holygrail.ai
  spf: false
hosts:
- cert_expires: Feb 19 22:22:04 2027 GMT
  host: www.holygrail.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Holy Grail Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Holy Grail, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Holy Grail
provider_slug: holy-grail
slug: holy-grail-domain-security
source_filename: holy-grail-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.holygrail.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 22:22:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: holygrail.ai\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/holy-grail/security/holy-grail-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Climate Tech
- Carbon Capture
- Batteries
- Hardware
- Y Combinator
---
