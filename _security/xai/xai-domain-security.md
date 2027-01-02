---
api_specs:
- filename: xai-api-key-api-openapi.yml
  format: yaml
  label: xAI Api Key API
  slug: xai-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-api-key-api-openapi.yml
- filename: xai-chat-api-openapi.yml
  format: yaml
  label: xAI Chat API
  slug: xai-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-chat-api-openapi.yml
- filename: xai-complete-api-openapi.yml
  format: yaml
  label: xAI Complete API
  slug: xai-complete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-complete-api-openapi.yml
- filename: xai-completions-api-openapi.yml
  format: yaml
  label: xAI Completions API
  slug: xai-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-completions-api-openapi.yml
- filename: xai-documents-api-openapi.yml
  format: yaml
  label: xAI Documents API
  slug: xai-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-documents-api-openapi.yml
- filename: xai-embedding-models-api-openapi.yml
  format: yaml
  label: xAI Embedding Models API
  slug: xai-embedding-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-embedding-models-api-openapi.yml
- filename: xai-embeddings-api-openapi.yml
  format: yaml
  label: xAI Embeddings API
  slug: xai-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-embeddings-api-openapi.yml
- filename: xai-files-api-openapi.yml
  format: yaml
  label: xAI Files API
  slug: xai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-files-api-openapi.yml
- filename: xai-image-generation-models-api-openapi.yml
  format: yaml
  label: xAI Image Generation Models API
  slug: xai-image-generation-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-image-generation-models-api-openapi.yml
- filename: xai-images-api-openapi.yml
  format: yaml
  label: xAI Images API
  slug: xai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-images-api-openapi.yml
- filename: xai-language-models-api-openapi.yml
  format: yaml
  label: xAI Language Models API
  slug: xai-language-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-language-models-api-openapi.yml
- filename: xai-messages-api-openapi.yml
  format: yaml
  label: xAI Messages API
  slug: xai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-messages-api-openapi.yml
- filename: xai-models-api-openapi.yml
  format: yaml
  label: xAI Models API
  slug: xai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-models-api-openapi.yml
- filename: xai-responses-api-openapi.yml
  format: yaml
  label: xAI Responses API
  slug: xai-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-responses-api-openapi.yml
- filename: xai-tokenize-text-api-openapi.yml
  format: yaml
  label: xAI Tokenize Text API
  slug: xai-tokenize-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-tokenize-text-api-openapi.yml
- filename: xai-video-generation-models-api-openapi.yml
  format: yaml
  label: xAI Video Generation Models API
  slug: xai-video-generation-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-video-generation-models-api-openapi.yml
- filename: xai-videos-api-openapi.yml
  format: yaml
  label: xAI Videos API
  slug: xai-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-videos-api-openapi.yml
- filename: xai-me-api-openapi.yml
  format: yaml
  label: xAI Me API
  slug: xai-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-me-api-openapi.yml
- filename: xai-skills-api-openapi.yml
  format: yaml
  label: xAI Skills API
  slug: xai-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-skills-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: x.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - globalsign
  - google
  - hubspot
  - microsoft
  - notion
  - slack
  - stripe
  - twilio
hosts:
- cert_expires: Feb 10 08:38:22 2027 GMT
  host: x.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 10 08:38:22 2027 GMT
  host: docs.x.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 10 08:38:22 2027 GMT
  host: api.x.ai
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
name: xAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for xAI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: xAI
provider_slug: xai
slug: xai-domain-security
source_filename: xai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: x.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 08:38:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.x.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 08:38:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.x.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 08:38:22 2027 GMT\n  hsts: null\ndomains:\n- domain: x.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue\
  \ \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - globalsign\n  - google\n  - hubspot\n  - microsoft\n  - notion\n  - slack\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xai/security/xai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- LLM
- Foundation Models
- Grok
- Generative AI
- Real-Time
- Image Generation
- Video Generation
---
