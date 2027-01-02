---
api_specs:
- filename: mazdek-ai-account-limits-webhooks-api-openapi.yml
  format: yaml
  label: Mazdek AI Account, limits & webhooks API
  slug: mazdek-ai-account-limits-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazdek-ai/openapi/mazdek-ai-account-limits-webhooks-api-openapi.yml
- filename: mazdek-ai-songs-stran-api-openapi.yml
  format: yaml
  label: Mazdek AI Songs (Stran) API
  slug: mazdek-ai-songs-stran-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazdek-ai/openapi/mazdek-ai-songs-stran-api-openapi.yml
- filename: mazdek-ai-speech-to-text-asr-api-openapi.yml
  format: yaml
  label: Mazdek AI Speech-to-Text (ASR) API
  slug: mazdek-ai-speech-to-text-asr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazdek-ai/openapi/mazdek-ai-speech-to-text-asr-api-openapi.yml
- filename: mazdek-ai-spell-check-rastniv-s-api-openapi.yml
  format: yaml
  label: Mazdek AI Spell check (Rastnivîs) API
  slug: mazdek-ai-spell-check-rastniv-s-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazdek-ai/openapi/mazdek-ai-spell-check-rastniv-s-api-openapi.yml
- filename: mazdek-ai-text-to-speech-tts-api-openapi.yml
  format: yaml
  label: Mazdek AI Text-to-Speech (TTS) API
  slug: mazdek-ai-text-to-speech-tts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazdek-ai/openapi/mazdek-ai-text-to-speech-tts-api-openapi.yml
- filename: mazdek-ai-translation-api-openapi.yml
  format: yaml
  label: Mazdek AI Translation API
  slug: mazdek-ai-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazdek-ai/openapi/mazdek-ai-translation-api-openapi.yml
- filename: mazdek-ai-chat-completions-api-openapi.yml
  format: yaml
  label: Mazdek AI Chat Completions API
  slug: mazdek-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazdek-ai/openapi/mazdek-ai-chat-completions-api-openapi.yml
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
  domain: mazdek.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 20:09:20 2027 GMT
  host: mazdek.ai
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan 18 16:27:16 2027 GMT
  host: api.mazdek.ai
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Mazdek AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mazdek AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Mazdek AI
provider_slug: mazdek-ai
slug: mazdek-ai-domain-security
source_filename: mazdek-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mazdek.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 20:09:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.mazdek.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 16:27:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mazdek.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mazdek-ai/security/mazdek-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Kurdish
- Translation
- Speech
- Voice
---
