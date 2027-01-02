---
api_specs:
- filename: mindlogic-audio-api-openapi.yml
  format: yaml
  label: Mindlogic Audio API
  slug: mindlogic-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindlogic/openapi/mindlogic-audio-api-openapi.yml
- filename: mindlogic-credits-api-openapi.yml
  format: yaml
  label: Mindlogic Credits API
  slug: mindlogic-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindlogic/openapi/mindlogic-credits-api-openapi.yml
- filename: mindlogic-gateway-api-openapi.yml
  format: yaml
  label: Mindlogic Gateway API
  slug: mindlogic-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindlogic/openapi/mindlogic-gateway-api-openapi.yml
- filename: mindlogic-images-api-openapi.yml
  format: yaml
  label: Mindlogic Images API
  slug: mindlogic-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindlogic/openapi/mindlogic-images-api-openapi.yml
- filename: mindlogic-models-api-openapi.yml
  format: yaml
  label: Mindlogic Models API
  slug: mindlogic-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindlogic/openapi/mindlogic-models-api-openapi.yml
- filename: mindlogic-video-api-openapi.yml
  format: yaml
  label: Mindlogic Video API
  slug: mindlogic-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindlogic/openapi/mindlogic-video-api-openapi.yml
- filename: mindlogic-chat-completions-api-openapi.yml
  format: yaml
  label: Mindlogic Chat Completions API
  slug: mindlogic-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindlogic/openapi/mindlogic-chat-completions-api-openapi.yml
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
  domain: mindlogic.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Mar  1 11:36:07 2027 GMT
  host: mindlogic.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 11:22:44 2027 GMT
  host: docs.mindlogic.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 24 00:19:55 2027 GMT
  host: factchat-cloud.mindlogic.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Mindlogic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mindlogic, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Mindlogic
provider_slug: mindlogic
slug: mindlogic-domain-security
source_filename: mindlogic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mindlogic.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 11:36:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.mindlogic.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 11:22:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: factchat-cloud.mindlogic.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 00:19:55 2027 GMT\n  hsts: null\ndomains:\n- domain: mindlogic.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/mindlogic/security/mindlogic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Generative AI
- Conversational AI
- LLM Gateway
- Chatbots
- API Gateway
- South Korea
---
