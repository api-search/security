---
api_specs:
- filename: genderize-gender-prediction-api-openapi.yml
  format: yaml
  label: Genderize.io Gender Prediction API
  slug: genderize-gender-prediction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genderize/openapi/genderize-gender-prediction-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: genderize.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 10:07:49 2027 GMT
  host: genderize.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 24 10:07:49 2027 GMT
  host: api.genderize.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Genderize.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Genderize.io, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Genderize.io
provider_slug: genderize
slug: genderize-domain-security
source_filename: genderize-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: genderize.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 24 10:07:49 2027 GMT\n  hsts: false\n- host: api.genderize.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 24 10:07:49 2027 GMT\n  hsts: null\ndomains:\n- domain: genderize.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/genderize/security/genderize-domain-security.yml
summary_line: TLSv1.2 · DNSSEC · DMARC
tags:
- Gender
- Name
- Predictions
- Demographics
- Machine Learning
- Statistics
---
