---
api_specs:
- filename: apick-app-openapi-generated.yml
  format: yaml
  label: apick-app API
  slug: apick-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apick-app/openapi/_ae-authored/apick-app-openapi-generated.yml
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
  domain: apick.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 04:32:31 2027 GMT
  host: apick.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: apick-app Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for apick-app, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: apick-app
provider_slug: apick-app
slug: apick-app-domain-security
source_filename: apick-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apick.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 04:32:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: apick.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apick-app/security/apick-app-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Korean
- Platform
- Data
- Services
---
