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
  domain: reduct.video
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 14:49:15 2027 GMT
  host: reduct.video
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 06:37:43 2027 GMT
  host: help.reduct.video
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 14:49:15 2027 GMT
  host: app.reduct.video
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Reduct Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Reduct, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Reduct
provider_slug: reduct
slug: reduct-domain-security
source_filename: reduct-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: reduct.video\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 14:49:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: help.reduct.video\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 06:37:43 2027 GMT\n  hsts: false\n- host: app.reduct.video\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 14:49:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: reduct.video\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reduct/security/reduct-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Application
- Video
- Transcription
- Translation
- Redaction
- Video Editing
- Media
- Artificial Intelligence
---
