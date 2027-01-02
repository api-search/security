---
api_specs:
- filename: emuluxe-com-openapi-generated.yml
  format: yaml
  label: emuluxe-com API
  slug: emuluxe-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emuluxe-com/openapi/_ae-authored/emuluxe-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: emuluxe.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  8 05:43:16 2027 GMT
  host: emuluxe.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 05:43:16 2027 GMT
  host: docs.emuluxe.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 05:43:16 2027 GMT
  host: app.emuluxe.com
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
name: emuluxe-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for emuluxe-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: emuluxe-com
provider_slug: emuluxe-com
slug: emuluxe-com-domain-security
source_filename: emuluxe-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: emuluxe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 05:43:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.emuluxe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 05:43:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.emuluxe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 05:43:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: emuluxe.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/emuluxe-com/security/emuluxe-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Mobile Simulation
- Developer Tools
- Artificial Intelligence
- Device Emulation
---
