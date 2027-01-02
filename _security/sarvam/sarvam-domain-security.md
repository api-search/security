---
api_specs:
- filename: sarvam-pronunciationdictionary-api-openapi.yml
  format: yaml
  label: Sarvam Pronunciation Dictionary API
  slug: sarvam-pronunciationdictionary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sarvam/openapi/sarvam-pronunciationdictionary-api-openapi.yml
- filename: sarvam-speechtotextjob-api-openapi.yml
  format: yaml
  label: Sarvam Speech To Text Job API
  slug: sarvam-speechtotextjob-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sarvam/openapi/sarvam-speechtotextjob-api-openapi.yml
- filename: sarvam-speechtotexttranslatejob-api-openapi.yml
  format: yaml
  label: Sarvam Speech To Text Translate Job API
  slug: sarvam-speechtotexttranslatejob-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sarvam/openapi/sarvam-speechtotexttranslatejob-api-openapi.yml
- filename: sarvam-text-api-openapi.yml
  format: yaml
  label: Sarvam Text API
  slug: sarvam-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sarvam/openapi/sarvam-text-api-openapi.yml
- filename: sarvam-chat-completions-api-openapi.yml
  format: yaml
  label: Sarvam Chat Completions API
  slug: sarvam-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sarvam/openapi/sarvam-chat-completions-api-openapi.yml
- filename: sarvam-document-intelligence-api-openapi.yml
  format: yaml
  label: Sarvam Document Intelligence API
  slug: sarvam-document-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sarvam/openapi/sarvam-document-intelligence-api-openapi.yml
- filename: sarvam-speech-to-text-api-openapi.yml
  format: yaml
  label: Sarvam Speech To Text API
  slug: sarvam-speech-to-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sarvam/openapi/sarvam-speech-to-text-api-openapi.yml
- filename: sarvam-text-to-speech-api-openapi.yml
  format: yaml
  label: Sarvam Text To Speech API
  slug: sarvam-text-to-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sarvam/openapi/sarvam-text-to-speech-api-openapi.yml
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
  domain: sarvam.ai
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - google
hosts:
- cert_expires: Feb  4 18:45:07 2027 GMT
  host: www.sarvam.ai
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb  9 01:27:06 2027 GMT
  host: docs.sarvam.ai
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
- cert_expires: Apr 15 23:59:59 2027 GMT
  host: api.sarvam.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sarvam Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sarvam, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sarvam
provider_slug: sarvam
slug: sarvam-domain-security
source_filename: sarvam-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sarvam.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:45:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.sarvam.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 01:27:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.sarvam.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 15 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: sarvam.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n\
  \  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sarvam/security/sarvam-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Speech-to-Text
- Text-to-Speech
- Translation
- LLM
- Document Intelligence
- Indian Languages
- Voice
- Real-Time
---
