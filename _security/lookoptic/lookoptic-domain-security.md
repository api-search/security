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
  domain: lookoptic.com
  spf: true
hosts:
- cert_expires: Feb 23 09:28:07 2027 GMT
  host: www.lookoptic.com
  hsts: true
  hsts_max_age: 7889238
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lookoptic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lookoptic, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Lookoptic
provider_slug: lookoptic
slug: lookoptic-domain-security
source_filename: lookoptic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lookoptic.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 09:28:07 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: lookoptic.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lookoptic/security/lookoptic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Retail
- Eyewear
- Reading Glasses
- Online Store
---
