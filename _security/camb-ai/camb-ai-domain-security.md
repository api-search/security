---
api_specs:
- filename: camb-ai-fastapi-api-openapi.yml
  format: yaml
  label: Camb.AI Fast API
  slug: camb-ai-fastapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/camb-ai/openapi/camb-ai-fastapi-api-openapi.yml
- filename: camb-ai-dubbing-api-openapi.yml
  format: yaml
  label: Camb.AI Dubbing API
  slug: camb-ai-dubbing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/camb-ai/openapi/camb-ai-dubbing-api-openapi.yml
- filename: camb-ai-languages-api-openapi.yml
  format: yaml
  label: Camb.AI Languages API
  slug: camb-ai-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/camb-ai/openapi/camb-ai-languages-api-openapi.yml
- filename: camb-ai-text-to-speech-api-openapi.yml
  format: yaml
  label: Camb.AI Text To Speech API
  slug: camb-ai-text-to-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/camb-ai/openapi/camb-ai-text-to-speech-api-openapi.yml
- filename: camb-ai-transcription-api-openapi.yml
  format: yaml
  label: Camb.AI Transcription API
  slug: camb-ai-transcription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/camb-ai/openapi/camb-ai-transcription-api-openapi.yml
- filename: camb-ai-translation-api-openapi.yml
  format: yaml
  label: Camb.AI Translation API
  slug: camb-ai-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/camb-ai/openapi/camb-ai-translation-api-openapi.yml
- filename: camb-ai-voices-api-openapi.yml
  format: yaml
  label: Camb.AI Voices API
  slug: camb-ai-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/camb-ai/openapi/camb-ai-voices-api-openapi.yml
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
  domain: camb.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 06:16:14 2027 GMT
  host: www.camb.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 14:46:28 2027 GMT
  host: docs.camb.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 12:55:36 2027 GMT
  host: client.camb.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Camb.AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Camb.AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Camb.AI
provider_slug: camb-ai
slug: camb-ai-domain-security
source_filename: camb-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.camb.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 06:16:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.camb.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 14:46:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: client.camb.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 12:55:36 2027 GMT\n  hsts: null\ndomains:\n- domain: camb.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/camb-ai/security/camb-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Text-to-Speech
- Dubbing
- Translation
- Transcription
- Voice Cloning
- Speech
- Real-Time
---
