---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: pickleball3.com
  spf: true
hosts:
- cert_expires: Jan 25 01:45:00 2027 GMT
  host: pickleball3.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pickleball3 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pickleball3, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Pickleball3
provider_slug: pickleball3-com
slug: pickleball3-com-domain-security
source_filename: pickleball3-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pickleball3.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 01:45:00 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: pickleball3.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pickleball3-com/security/pickleball3-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Pickleball
- Gear Reviews
- Strategy Guides
---
