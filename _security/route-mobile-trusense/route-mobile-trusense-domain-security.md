---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rmlconnect.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - postman
hosts:
- cert_expires: Jan 19 23:08:18 2027 GMT
  host: developer.rmlconnect.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Route Mobile / TruSense Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Route Mobile / TruSense, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Route Mobile / TruSense
provider_slug: route-mobile-trusense
slug: route-mobile-trusense-domain-security
source_filename: route-mobile-trusense-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.rmlconnect.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 23:08:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rmlconnect.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - postman\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/route-mobile-trusense/security/route-mobile-trusense-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CPaaS
- Messaging
- Voice
- Email
- Verification
- Company
---
