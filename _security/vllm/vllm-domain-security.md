---
api_specs:
- filename: vllm-audio-api-openapi.yml
  format: yaml
  label: vLLM Audio API
  slug: vllm-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vllm/openapi/vllm-audio-api-openapi.yml
- filename: vllm-completions-api-openapi.yml
  format: yaml
  label: vLLM Completions API
  slug: vllm-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vllm/openapi/vllm-completions-api-openapi.yml
- filename: vllm-embeddings-api-openapi.yml
  format: yaml
  label: vLLM Embeddings API
  slug: vllm-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vllm/openapi/vllm-embeddings-api-openapi.yml
- filename: vllm-scoring-api-openapi.yml
  format: yaml
  label: vLLM Scoring API
  slug: vllm-scoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vllm/openapi/vllm-scoring-api-openapi.yml
- filename: vllm-tokenize-api-openapi.yml
  format: yaml
  label: vLLM Tokenize API
  slug: vllm-tokenize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vllm/openapi/vllm-tokenize-api-openapi.yml
- filename: vllm-chat-completions-api-openapi.yml
  format: yaml
  label: vLLM Chat Completions API
  slug: vllm-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vllm/openapi/vllm-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vllm.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 17 01:29:03 2027 GMT
  host: docs.vllm.ai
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: vLLM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for vLLM, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: vLLM
provider_slug: vllm
slug: vllm-domain-security
source_filename: vllm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docs.vllm.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 01:29:03 2027 GMT\n  hsts: false\ndomains:\n- domain: vllm.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vllm/security/vllm-domain-security.yml
summary_line: TLSv1.3
tags:
- LLM
- Inference
- Open Source
- GPU
- OpenAI-Compatible
- Self-Hosted
---
