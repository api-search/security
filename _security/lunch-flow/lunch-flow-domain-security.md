---
api_specs:
- filename: lunch-flow-openapi-generated.yml
  format: yaml
  label: Lunch Flow API
  slug: lunch-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunch-flow/openapi/_ae-authored/lunch-flow-openapi-generated.yml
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
  domain: lunchflow.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 03:29:02 2027 GMT
  host: www.lunchflow.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 11:06:35 2027 GMT
  host: lunchflow.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Lunch Flow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lunch Flow, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Lunch Flow
provider_slug: lunch-flow
slug: lunch-flow-domain-security
source_filename: lunch-flow-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lunchflow.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 03:29:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: lunchflow.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 11:06:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: lunchflow.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lunch-flow/security/lunch-flow-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fintech
- Banking
- Integration
- OpenAPI
- Developers
---
