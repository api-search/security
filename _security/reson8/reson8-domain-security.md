---
api_specs:
- filename: reson8-auth-api-openapi.yml
  format: yaml
  label: Reson8 Auth API
  slug: reson8-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reson8/openapi/reson8-auth-api-openapi.yml
- filename: reson8-custom-models-api-openapi.yml
  format: yaml
  label: Reson8 Custom Models API
  slug: reson8-custom-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reson8/openapi/reson8-custom-models-api-openapi.yml
- filename: reson8-speech-to-text-api-openapi.yml
  format: yaml
  label: Reson8 Speech to Text API
  slug: reson8-speech-to-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reson8/openapi/reson8-speech-to-text-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: reson8.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 17:11:37 2027 GMT
  host: www.reson8.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  5 06:20:20 2027 GMT
  host: docs.reson8.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 06:20:20 2027 GMT
  host: api.reson8.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Reson8 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Reson8, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Reson8
provider_slug: reson8
slug: reson8-domain-security
source_filename: reson8-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.reson8.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 17:11:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.reson8.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 06:20:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.reson8.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 06:20:20 2027 GMT\n  hsts: null\ndomains:\n- domain: reson8.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reson8/security/reson8-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Speech Recognition
- Speech-to-Text
- Voice AI
- Transcription
- Diarization
- Machine Learning
- Developers
---
