---
api_specs:
- filename: uberduck-conversational-api-openapi.yml
  format: yaml
  label: Uberduck Conversational API
  slug: uberduck-conversational-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uberduck/openapi/uberduck-conversational-api-openapi.yml
- filename: uberduck-models-api-openapi.yml
  format: yaml
  label: Uberduck Models API
  slug: uberduck-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uberduck/openapi/uberduck-models-api-openapi.yml
- filename: uberduck-text-to-speech-api-openapi.yml
  format: yaml
  label: Uberduck Text-to-Speech API
  slug: uberduck-text-to-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uberduck/openapi/uberduck-text-to-speech-api-openapi.yml
- filename: uberduck-voices-api-openapi.yml
  format: yaml
  label: Uberduck Voices API
  slug: uberduck-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uberduck/openapi/uberduck-voices-api-openapi.yml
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
  domain: uberduck.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 01:02:25 2027 GMT
  host: uberduck.ai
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
- cert_expires: Mar  3 02:18:01 2027 GMT
  host: docs.uberduck.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 01:02:25 2027 GMT
  host: api.uberduck.ai
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Uberduck Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Uberduck, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Uberduck
provider_slug: uberduck
slug: uberduck-domain-security
source_filename: uberduck-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: uberduck.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 01:02:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.uberduck.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 02:18:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.uberduck.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 01:02:25 2027 GMT\n  hsts: null\ndomains:\n- domain: uberduck.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uberduck/security/uberduck-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Text-to-Speech
- Voice
- Voice Cloning
- Speech Synthesis
- Conversational AI
---
