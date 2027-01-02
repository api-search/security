---
api_specs:
- filename: siliconflow-audio-api-openapi.yml
  format: yaml
  label: SiliconFlow Audio API
  slug: siliconflow-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siliconflow/openapi/siliconflow-audio-api-openapi.yml
- filename: siliconflow-completions-api-openapi.yml
  format: yaml
  label: SiliconFlow Completions API
  slug: siliconflow-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siliconflow/openapi/siliconflow-completions-api-openapi.yml
- filename: siliconflow-embeddings-api-openapi.yml
  format: yaml
  label: SiliconFlow Embeddings API
  slug: siliconflow-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siliconflow/openapi/siliconflow-embeddings-api-openapi.yml
- filename: siliconflow-images-api-openapi.yml
  format: yaml
  label: SiliconFlow Images API
  slug: siliconflow-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siliconflow/openapi/siliconflow-images-api-openapi.yml
- filename: siliconflow-messages-api-openapi.yml
  format: yaml
  label: SiliconFlow Messages API
  slug: siliconflow-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siliconflow/openapi/siliconflow-messages-api-openapi.yml
- filename: siliconflow-models-api-openapi.yml
  format: yaml
  label: SiliconFlow Models API
  slug: siliconflow-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siliconflow/openapi/siliconflow-models-api-openapi.yml
- filename: siliconflow-rerank-api-openapi.yml
  format: yaml
  label: SiliconFlow Rerank API
  slug: siliconflow-rerank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siliconflow/openapi/siliconflow-rerank-api-openapi.yml
- filename: siliconflow-user-api-openapi.yml
  format: yaml
  label: SiliconFlow User API
  slug: siliconflow-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siliconflow/openapi/siliconflow-user-api-openapi.yml
- filename: siliconflow-videos-api-openapi.yml
  format: yaml
  label: SiliconFlow Videos API
  slug: siliconflow-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siliconflow/openapi/siliconflow-videos-api-openapi.yml
- filename: siliconflow-chat-completions-api-openapi.yml
  format: yaml
  label: SiliconFlow Chat Completions API
  slug: siliconflow-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siliconflow/openapi/siliconflow-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: siliconflow.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 17 08:55:17 2027 GMT
  host: siliconflow.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 09:19:16 2027 GMT
  host: docs.siliconflow.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 17:12:54 2027 GMT
  host: api.siliconflow.com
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
name: SiliconFlow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SiliconFlow, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: SiliconFlow
provider_slug: siliconflow
slug: siliconflow-domain-security
source_filename: siliconflow-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: siliconflow.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 08:55:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.siliconflow.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 09:19:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.siliconflow.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 17:12:54 2027 GMT\n  hsts: null\ndomains:\n- domain: siliconflow.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/siliconflow/security/siliconflow-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- LLM
- Inference
- Open Source
- OpenAI-Compatible
- Anthropic Compatible
- Image Generation
- Audio
- Video
---
