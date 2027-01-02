---
api_specs:
- filename: nabla-authentication-api-openapi.yml
  format: yaml
  label: Nabla Authentication API
  slug: nabla-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nabla/openapi/nabla-authentication-api-openapi.yml
- filename: nabla-transcription-api-openapi.yml
  format: yaml
  label: Nabla Transcription API
  slug: nabla-transcription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nabla/openapi/nabla-transcription-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nabla.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - notion
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Feb 27 09:47:07 2027 GMT
  host: www.nabla.com
  hsts: false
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
- cert_expires: Feb  9 00:12:08 2027 GMT
  host: docs.nabla.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 10 11:28:35 2027 GMT
  host: api.nabla.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nabla Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nabla, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Nabla
provider_slug: nabla
slug: nabla-domain-security
source_filename: nabla-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nabla.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 09:47:07 2027 GMT\n  hsts: false\n- host: docs.nabla.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 00:12:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.nabla.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 11:28:35 2027 GMT\n  hsts: null\ndomains:\n- domain: nabla.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - notion\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n \
  \ dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nabla/security/nabla-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- Ambient AI
- Clinical Documentation
- Medical Transcription
- Speech Recognition
- FHIR
- SOAP Notes
- Voice
- EHR Integration
---
