---
api_specs:
- filename: gradium-metering-api-openapi.yml
  format: yaml
  label: Gradium Metering API
  slug: gradium-metering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gradium/openapi/gradium-metering-api-openapi.yml
- filename: gradium-pronunciations-api-openapi.yml
  format: yaml
  label: Gradium Pronunciations API
  slug: gradium-pronunciations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gradium/openapi/gradium-pronunciations-api-openapi.yml
- filename: gradium-s2s-api-openapi.yml
  format: yaml
  label: Gradium S2S API
  slug: gradium-s2s-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gradium/openapi/gradium-s2s-api-openapi.yml
- filename: gradium-stt-api-openapi.yml
  format: yaml
  label: Gradium STT API
  slug: gradium-stt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gradium/openapi/gradium-stt-api-openapi.yml
- filename: gradium-tts-api-openapi.yml
  format: yaml
  label: Gradium TTS API
  slug: gradium-tts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gradium/openapi/gradium-tts-api-openapi.yml
- filename: gradium-voices-api-openapi.yml
  format: yaml
  label: Gradium Voices API
  slug: gradium-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gradium/openapi/gradium-voices-api-openapi.yml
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
  domain: gradium.ai
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb 21 10:18:32 2027 GMT
  host: gradium.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 05:05:27 2027 GMT
  host: docs.gradium.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 05:46:14 2027 GMT
  host: api.gradium.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gradium Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gradium, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Gradium
provider_slug: gradium
slug: gradium-domain-security
source_filename: gradium-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gradium.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 10:18:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.gradium.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 05:05:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.gradium.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 05:46:14 2027 GMT\n  hsts: null\ndomains:\n- domain: gradium.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gradium/security/gradium-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Voice AI
- Text-to-Speech
- Speech-to-Text
- Speech to Speech
- Voice Cloning
- Audio
- Real-Time Streaming
- WebSocket
- Developer API
- Voice Agents
- Real-Time
---
