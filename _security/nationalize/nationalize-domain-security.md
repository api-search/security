---
api_specs:
- filename: nationalize-nationality-api-openapi.yml
  format: yaml
  label: Nationalize.io Nationality API
  slug: nationalize-nationality-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nationalize/openapi/nationalize-nationality-api-openapi.yml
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
  domain: nationalize.io
  mta_sts: false
  mx: 1
  null_mx: true
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 10:07:49 2027 GMT
  host: nationalize.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 24 10:07:49 2027 GMT
  host: api.nationalize.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Nationalize.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nationalize.io, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Nationalize.io
provider_slug: nationalize
slug: nationalize-domain-security
source_filename: nationalize-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nationalize.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 24 10:07:49 2027 GMT\n  hsts: false\n- host: api.nationalize.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 24 10:07:49 2027 GMT\n  hsts: null\ndomains:\n- domain: nationalize.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nationalize/security/nationalize-domain-security.yml
summary_line: TLSv1.2 · DNSSEC
tags:
- Nationality
- Name Prediction
- Demographics
- Probabilistic Models
- People
---
