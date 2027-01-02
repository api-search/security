---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: thefyndergroup.com
  spf: true
hosts:
- cert_expires: Feb  3 23:04:54 2027 GMT
  host: thefyndergroup.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: The Fynder Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Fynder Group, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: The Fynder Group
provider_slug: thefyndergroup-com
slug: thefyndergroup-com-domain-security
source_filename: thefyndergroup-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thefyndergroup.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:04:54 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: thefyndergroup.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thefyndergroup-com/security/thefyndergroup-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Food
- Biopharma
- Materials
- Biotechnology
---
