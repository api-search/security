---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: audacyinc.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun  4 07:02:03 2027 GMT
  host: www.audacyinc.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Audacy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Audacy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Audacy
provider_slug: audacy
slug: audacy-domain-security
source_filename: audacy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.audacyinc.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  4 07:02:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: audacyinc.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/audacy/security/audacy-domain-security.yml
summary_line: TLSv1.2 · HSTS
tags:
- Audio
- Radio
- Podcasts
- Streaming
- Broadcasting
- Media
- Advertising
- Content
- Sports
- News
- Music
- Entertainment
- Audio Advertising
- AdTech
- Programmatic Audio
- Audacy
- Entercom
- Post Bankruptcy
- Privately Held
- Amperwave
- Cadence13
- Pineapple Street Studios
- Podcorn
- BetMGM Network
- Creator Lab
---
