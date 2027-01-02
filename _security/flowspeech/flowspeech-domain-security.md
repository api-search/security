---
api_specs:
- filename: flowspeech-quota-api-openapi.yml
  format: yaml
  label: FlowSpeech Quota API
  slug: flowspeech-quota-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowspeech/openapi/flowspeech-quota-api-openapi.yml
- filename: flowspeech-tts-api-openapi.yml
  format: yaml
  label: FlowSpeech Tts API
  slug: flowspeech-tts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowspeech/openapi/flowspeech-tts-api-openapi.yml
- filename: flowspeech-voices-api-openapi.yml
  format: yaml
  label: FlowSpeech Voices API
  slug: flowspeech-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowspeech/openapi/flowspeech-voices-api-openapi.yml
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
  domain: flowspeech.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 21:03:26 2027 GMT
  host: flowspeech.io
  hsts: true
  hsts_max_age: 63072000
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
name: FlowSpeech Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FlowSpeech, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: FlowSpeech
provider_slug: flowspeech
slug: flowspeech-domain-security
source_filename: flowspeech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flowspeech.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 21:03:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: flowspeech.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flowspeech/security/flowspeech-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Text-to-Speech
- Artificial Intelligence
- Voice
- Asynchronous
---
