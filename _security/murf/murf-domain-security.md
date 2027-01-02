---
api_specs:
- filename: murf-auth-api-openapi.yml
  format: yaml
  label: Murf Auth API
  slug: murf-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murf/openapi/murf-auth-api-openapi.yml
- filename: murf-jobs-api-openapi.yml
  format: yaml
  label: Murf Jobs API
  slug: murf-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murf/openapi/murf-jobs-api-openapi.yml
- filename: murf-languages-api-openapi.yml
  format: yaml
  label: Murf Languages API
  slug: murf-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murf/openapi/murf-languages-api-openapi.yml
- filename: murf-projects-api-openapi.yml
  format: yaml
  label: Murf Projects API
  slug: murf-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murf/openapi/murf-projects-api-openapi.yml
- filename: murf-text-api-openapi.yml
  format: yaml
  label: Murf Text API
  slug: murf-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murf/openapi/murf-text-api-openapi.yml
- filename: murf-voicechanger-api-openapi.yml
  format: yaml
  label: Murf Voice Changer API
  slug: murf-voicechanger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murf/openapi/murf-voicechanger-api-openapi.yml
- filename: murf-voicecloning-api-openapi.yml
  format: yaml
  label: Murf Voice Cloning API
  slug: murf-voicecloning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murf/openapi/murf-voicecloning-api-openapi.yml
- filename: murf-speech-to-text-api-openapi.yml
  format: yaml
  label: Murf Speech To Text API
  slug: murf-speech-to-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murf/openapi/murf-speech-to-text-api-openapi.yml
- filename: murf-text-to-speech-api-openapi.yml
  format: yaml
  label: Murf Text To Speech API
  slug: murf-text-to-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murf/openapi/murf-text-to-speech-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-28'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: murf.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Mar 15 23:59:59 2027 GMT
  host: murf.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 18 00:18:33 2027 GMT
  host: api.murf.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  9 23:59:59 2027 GMT
  host: global.api.murf.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Murf Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Murf, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Murf
provider_slug: murf
slug: murf-domain-security
source_filename: murf-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: murf.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.murf.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 18 00:18:33 2027 GMT\n  hsts: null\n- host: global.api.murf.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  9 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: murf.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/murf/security/murf-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Voice
- Text-to-Speech
- Voiceover
- Dubbing
- Audio
- Real-Time
---
