---
api_specs:
- filename: wanapis-audio-api-openapi.yml
  format: yaml
  label: WanAPIs Audio API
  slug: wanapis-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wanapis/openapi/wanapis-audio-api-openapi.yml
- filename: wanapis-completions-api-openapi.yml
  format: yaml
  label: WanAPIs Completions API
  slug: wanapis-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wanapis/openapi/wanapis-completions-api-openapi.yml
- filename: wanapis-embeddings-api-openapi.yml
  format: yaml
  label: WanAPIs Embeddings API
  slug: wanapis-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wanapis/openapi/wanapis-embeddings-api-openapi.yml
- filename: wanapis-images-api-openapi.yml
  format: yaml
  label: WanAPIs Images API
  slug: wanapis-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wanapis/openapi/wanapis-images-api-openapi.yml
- filename: wanapis-models-api-openapi.yml
  format: yaml
  label: WanAPIs Models API
  slug: wanapis-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wanapis/openapi/wanapis-models-api-openapi.yml
- filename: wanapis-responses-api-openapi.yml
  format: yaml
  label: WanAPIs Responses API
  slug: wanapis-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wanapis/openapi/wanapis-responses-api-openapi.yml
- filename: wanapis-tasks-api-openapi.yml
  format: yaml
  label: WanAPIs Tasks API
  slug: wanapis-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wanapis/openapi/wanapis-tasks-api-openapi.yml
- filename: wanapis-chat-completions-api-openapi.yml
  format: yaml
  label: WanAPIs Chat Completions API
  slug: wanapis-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wanapis/openapi/wanapis-chat-completions-api-openapi.yml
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
  domain: wanapis.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 26 09:16:41 2027 GMT
  host: wanapis.com
  hsts: false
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
- cert_expires: Jan 26 09:16:41 2027 GMT
  host: api.wanapis.com
  hsts: false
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
name: WanAPIs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WanAPIs, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: WanAPIs
provider_slug: wanapis
slug: wanapis-domain-security
source_filename: wanapis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wanapis.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 09:16:41 2027 GMT\n  hsts: false\n- host: api.wanapis.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 09:16:41 2027 GMT\n  hsts: false\ndomains:\n- domain: wanapis.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wanapis/security/wanapis-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- LLM Gateway
- AI API Gateway
- OpenAI-Compatible
- Model Marketplace
- LLM
- GPT
- Claude
- Gemini
- DeepSeek
- Image Generation
- Video Generation
- Audio
- Multi-Modal
- Routing
- Failover
---
