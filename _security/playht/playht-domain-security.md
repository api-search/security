---
api_specs:
- filename: playht-asyncapi.yml
  format: yaml
  label: PlayAI Text-to-Speech API
  slug: tts-api
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/playht/refs/heads/main/asyncapi/playht-asyncapi.yml
- filename: playht-asyncapi.yml
  format: yaml
  label: PlayAI Voice Agents API
  slug: agents-api
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/playht/refs/heads/main/asyncapi/playht-asyncapi.yml
- filename: playht-agents-api-openapi.yml
  format: yaml
  label: PlayHT Agents API
  slug: playht-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playht/openapi/playht-agents-api-openapi.yml
- filename: playht-conversations-api-openapi.yml
  format: yaml
  label: PlayHT Conversations API
  slug: playht-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playht/openapi/playht-conversations-api-openapi.yml
- filename: playht-external-functions-api-openapi.yml
  format: yaml
  label: PlayHT External Functions API
  slug: playht-external-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playht/openapi/playht-external-functions-api-openapi.yml
- filename: playht-playnote-api-openapi.yml
  format: yaml
  label: PlayHT PlayNote API
  slug: playht-playnote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playht/openapi/playht-playnote-api-openapi.yml
- filename: playht-tts-api-openapi.yml
  format: yaml
  label: PlayHT TTS API
  slug: playht-tts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playht/openapi/playht-tts-api-openapi.yml
- filename: playht-voices-api-openapi.yml
  format: yaml
  label: PlayHT Voices API
  slug: playht-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playht/openapi/playht-voices-api-openapi.yml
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
  domain: play.ht
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - docusign
  - google
  - stripe
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: play.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - docusign
  - google
hosts:
- host: play.ht
  https: false
  https_record:
    present: false
- host: docs.play.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has expired (_ssl.c:1130)'
- host: api.play.ai
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PlayHT Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PlayHT, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PlayHT
provider_slug: playht
slug: playht-domain-security
source_filename: playht-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: play.ht\n  https_record:\n    present: false\n  https: false\n- host: docs.play.ai\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has\n    expired (_ssl.c:1130)'\n  hsts: null\n- host: api.play.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: play.ht\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - docusign\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: play.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - docusign\n  - google\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/playht/security/playht-domain-security.yml
summary_line: DMARC
tags:
- Voice
- Text-to-Speech
- Voice Cloning
- Voice Agents
- Streaming
- Play Dialog
- Play 3.0
- Play Note
- Multilingual
- Real-Time
- Defunct
---
