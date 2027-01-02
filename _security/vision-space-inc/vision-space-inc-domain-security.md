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
  domain: visionspace.co.kr
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Mar  8 21:39:11 2027 GMT
  host: visionspace.co.kr
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vision Space Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vision Space, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Vision Space
provider_slug: vision-space-inc
slug: vision-space-inc-domain-security
source_filename: vision-space-inc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: visionspace.co.kr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 21:39:11 2027 GMT\n  hsts: false\ndomains:\n- domain: visionspace.co.kr\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vision-space-inc/security/vision-space-inc-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Robotics
- Simulation
- Digital Twin
- Physical AI
- Manufacturing
- Logistics
---
