---
api_specs:
- filename: pyannoteai-media-api-openapi.yml
  format: yaml
  label: PyannoteAI Media API
  slug: pyannoteai-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pyannoteai/openapi/pyannoteai-media-api-openapi.yml
- filename: pyannoteai-streaming-api-openapi.yml
  format: yaml
  label: PyannoteAI Streaming API
  slug: pyannoteai-streaming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pyannoteai/openapi/pyannoteai-streaming-api-openapi.yml
- filename: pyannoteai-jobs-api-openapi.yml
  format: yaml
  label: PyannoteAI Jobs API
  slug: pyannoteai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pyannoteai/openapi/pyannoteai-jobs-api-openapi.yml
- filename: pyannoteai-operations-api-openapi.yml
  format: yaml
  label: PyannoteAI Operations API
  slug: pyannoteai-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pyannoteai/openapi/pyannoteai-operations-api-openapi.yml
- filename: pyannoteai-test-api-openapi.yml
  format: yaml
  label: PyannoteAI Test API
  slug: pyannoteai-test-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pyannoteai/openapi/pyannoteai-test-api-openapi.yml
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
  domain: pyannote.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Mar 13 15:07:36 2027 GMT
  host: pyannote.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 11:17:05 2027 GMT
  host: docs.pyannote.ai
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan  8 17:06:32 2027 GMT
  host: api.pyannote.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PyannoteAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PyannoteAI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PyannoteAI
provider_slug: pyannoteai
slug: pyannoteai-domain-security
source_filename: pyannoteai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pyannote.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 15:07:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.pyannote.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 11:17:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.pyannote.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 17:06:32 2027 GMT\n  hsts: null\ndomains:\n- domain: pyannote.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pyannoteai/security/pyannoteai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Ai Data
- Speech Recognition
- Speaker Diarization
- Audio
- Voice AI
- Machine Learning
- Transcription
- Streaming
- Webhook
- Real-Time
- A2A
---
