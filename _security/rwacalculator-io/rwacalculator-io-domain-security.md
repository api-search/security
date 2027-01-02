---
api_specs:
- filename: rwacalculator-io-irb-api-openapi.yml
  format: yaml
  label: Risk Calculation Irb API
  slug: rwacalculator-io-irb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rwacalculator-io/openapi/rwacalculator-io-irb-api-openapi.yml
- filename: rwacalculator-io-sa-api-openapi.yml
  format: yaml
  label: Risk Calculation Sa API
  slug: rwacalculator-io-sa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rwacalculator-io/openapi/rwacalculator-io-sa-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-29'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rwacalculator.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 20:15:24 2027 GMT
  host: rwacalculator.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Risk Calculation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Risk Calculation, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Risk Calculation
provider_slug: rwacalculator-io
slug: rwacalculator-io-domain-security
source_filename: rwacalculator-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rwacalculator.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 20:15:24 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: rwacalculator.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rwacalculator-io/security/rwacalculator-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Finance
- Banking
- BaselIV
- Risk
---
