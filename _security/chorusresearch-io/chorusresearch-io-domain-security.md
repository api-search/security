---
api_specs:
- filename: chorusresearch-io-openapi-generated.yml
  format: yaml
  label: chorusresearch-io API
  slug: chorusresearch-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chorusresearch-io/openapi/_ae-authored/chorusresearch-io-openapi-generated.yml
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
  domain: chorusresearch.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 21 12:42:19 2027 GMT
  host: chorusresearch.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 00:51:45 2027 GMT
  host: api.chorusresearch.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: chorusresearch-io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for chorusresearch-io, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: chorusresearch-io
provider_slug: chorusresearch-io
slug: chorusresearch-io-domain-security
source_filename: chorusresearch-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chorusresearch.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 12:42:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.chorusresearch.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 00:51:45 2027 GMT\n  hsts: null\ndomains:\n- domain: chorusresearch.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chorusresearch-io/security/chorusresearch-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Surveys
- Artificial Intelligence
- Research
- MCP
- Automation
---
