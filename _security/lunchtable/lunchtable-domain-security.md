---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: lunchtable.ai
  spf: true
hosts:
- cert_expires: Mar  7 23:51:51 2027 GMT
  host: lunchtable.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: LunchTable Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LunchTable, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: LunchTable
provider_slug: lunchtable
slug: lunchtable-domain-security
source_filename: lunchtable-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lunchtable.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 23:51:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lunchtable.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lunchtable/security/lunchtable-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Advocacy
- Marketing
- Community
- Analytics
- Software-as-a-Service
---
