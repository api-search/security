---
api_specs:
- filename: agify-io-age-prediction-api-openapi.yml
  format: yaml
  label: Agify.io Age Prediction API
  slug: agify-io-age-prediction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agify-io/openapi/agify-io-age-prediction-api-openapi.yml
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
  domain: agify.io
  mta_sts: false
  mx: 1
  null_mx: true
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 10:07:49 2027 GMT
  host: www.agify.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 24 10:07:49 2027 GMT
  host: agify.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 24 10:07:49 2027 GMT
  host: api.agify.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Agify.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agify.io, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Agify.io
provider_slug: agify-io
slug: agify-io-domain-security
source_filename: agify-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.agify.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 24 10:07:49 2027 GMT\n  hsts: false\n- host: agify.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 24 10:07:49 2027 GMT\n  hsts: false\n- host: api.agify.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 24 10:07:49 2027 GMT\n  hsts: null\ndomains:\n- domain: agify.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agify-io/security/agify-io-domain-security.yml
summary_line: TLSv1.2 · DNSSEC
tags:
- Age Prediction
- Name Analysis
- Demographics
- REST API
- No‑code Integration
- Analytics
---
