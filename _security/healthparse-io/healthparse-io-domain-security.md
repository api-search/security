---
api_specs:
- filename: healthparse-io-openapi-generated.yml
  format: yaml
  label: Healthparse API
  slug: healthparse-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthparse-io/openapi/_ae-authored/healthparse-io-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: healthparse.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 18:07:20 2027 GMT
  host: healthparse.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 08:44:09 2027 GMT
  host: api.healthparse.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Healthparse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Healthparse, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Healthparse
provider_slug: healthparse-io
slug: healthparse-io-domain-security
source_filename: healthparse-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: healthparse.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 18:07:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.healthparse.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 08:44:09 2027 GMT\n  hsts: null\ndomains:\n- domain: healthparse.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/healthparse-io/security/healthparse-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Healthcare
- Data
- Datasets
- Analytics
---
