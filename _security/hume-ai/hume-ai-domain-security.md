---
api_specs:
- filename: hume-ai-subpackage-batch-api-openapi.yml
  format: yaml
  label: Hume AI Subpackage Batch API
  slug: hume-ai-subpackage-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hume-ai/openapi/hume-ai-subpackage-batch-api-openapi.yml
- filename: hume-ai-subpackage-chatgroups-api-openapi.yml
  format: yaml
  label: Hume AI Subpackage Chat Groups API
  slug: hume-ai-subpackage-chatgroups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hume-ai/openapi/hume-ai-subpackage-chatgroups-api-openapi.yml
- filename: hume-ai-subpackage-chats-api-openapi.yml
  format: yaml
  label: Hume AI Subpackage Chats API
  slug: hume-ai-subpackage-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hume-ai/openapi/hume-ai-subpackage-chats-api-openapi.yml
- filename: hume-ai-subpackage-configs-api-openapi.yml
  format: yaml
  label: Hume AI Subpackage Configs API
  slug: hume-ai-subpackage-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hume-ai/openapi/hume-ai-subpackage-configs-api-openapi.yml
- filename: hume-ai-subpackage-controlplane-api-openapi.yml
  format: yaml
  label: Hume AI Subpackage Control Plane API
  slug: hume-ai-subpackage-controlplane-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hume-ai/openapi/hume-ai-subpackage-controlplane-api-openapi.yml
- filename: hume-ai-subpackage-prompts-api-openapi.yml
  format: yaml
  label: Hume AI Subpackage Prompts API
  slug: hume-ai-subpackage-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hume-ai/openapi/hume-ai-subpackage-prompts-api-openapi.yml
- filename: hume-ai-subpackage-tools-api-openapi.yml
  format: yaml
  label: Hume AI Subpackage Tools API
  slug: hume-ai-subpackage-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hume-ai/openapi/hume-ai-subpackage-tools-api-openapi.yml
- filename: hume-ai-subpackage-voices-api-openapi.yml
  format: yaml
  label: Hume AI Subpackage Voices API
  slug: hume-ai-subpackage-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hume-ai/openapi/hume-ai-subpackage-voices-api-openapi.yml
- filename: hume-ai-speech-to-speech-evi-api-openapi.yml
  format: yaml
  label: Hume AI Speech To Speech (EVI) API
  slug: hume-ai-speech-to-speech-evi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hume-ai/openapi/hume-ai-speech-to-speech-evi-api-openapi.yml
- filename: hume-ai-tts-api-openapi.yml
  format: yaml
  label: Hume AI Tts API
  slug: hume-ai-tts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hume-ai/openapi/hume-ai-tts-api-openapi.yml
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
  domain: hume.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - notion
  - openai
  - stripe
hosts:
- cert_expires: Feb 11 13:03:13 2027 GMT
  host: www.hume.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 19:57:16 2027 GMT
  host: dev.hume.ai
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
- cert_expires: Mar  6 21:50:05 2027 GMT
  host: api.hume.ai
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hume AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hume AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Hume AI
provider_slug: hume-ai
slug: hume-ai-domain-security
source_filename: hume-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hume.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 13:03:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: dev.hume.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 19:57:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.hume.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 21:50:05 2027 GMT\n  hsts: null\ndomains:\n- domain: hume.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - notion\n  - openai\n  - stripe\n  mx: 1\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hume-ai/security/hume-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Voice
- Empathic
- Emotion
- Multi-Modal
- Conversational AI
- Real-Time
---
