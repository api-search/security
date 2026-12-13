---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: raised500.com
  spf: true
hosts:
- cert_expires: Jan 27 11:50:44 2027 GMT
  host: raised500.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Raised500 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Raised500, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Raised500
provider_slug: raised500-com
slug: raised500-com-domain-security
source_filename: raised500-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: raised500.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 11:50:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: raised500.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/raised500-com/security/raised500-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Startups
- Funding
- Data
- Index
- Free
---
