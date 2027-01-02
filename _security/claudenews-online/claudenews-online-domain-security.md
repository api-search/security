---
api_specs:
- filename: claudenews-online-openapi-generated.yml
  format: yaml
  label: Claude News API
  slug: claudenews-online-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claudenews-online/openapi/_ae-authored/claudenews-online-openapi-generated.yml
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
  domain: claudenews.online
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 17 13:40:23 2027 GMT
  host: claudenews.online
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Claude News Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Claude News, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Claude News
provider_slug: claudenews-online
slug: claudenews-online-domain-security
source_filename: claudenews-online-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: claudenews.online\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 13:40:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: claudenews.online\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/claudenews-online/security/claudenews-online-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- News
- Artificial Intelligence
- Anthropic
- Real-Time
- Aggregator
---
