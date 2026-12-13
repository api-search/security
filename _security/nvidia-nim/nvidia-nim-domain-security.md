---
api_specs:
- filename: nvidia-nim-completions-api-openapi.yml
  format: yaml
  label: NVIDIA NIM Completions API
  slug: nvidia-nim-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nvidia-nim/openapi/nvidia-nim-completions-api-openapi.yml
- filename: nvidia-nim-embeddings-api-openapi.yml
  format: yaml
  label: NVIDIA NIM Embeddings API
  slug: nvidia-nim-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nvidia-nim/openapi/nvidia-nim-embeddings-api-openapi.yml
- filename: nvidia-nim-reranking-api-openapi.yml
  format: yaml
  label: NVIDIA NIM Reranking API
  slug: nvidia-nim-reranking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nvidia-nim/openapi/nvidia-nim-reranking-api-openapi.yml
- filename: nvidia-nim-models-api-openapi.yml
  format: yaml
  label: NVIDIA NIM Models API
  slug: nvidia-nim-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nvidia-nim/openapi/nvidia-nim-models-api-openapi.yml
- filename: nvidia-nim-health-api-openapi.yml
  format: yaml
  label: NVIDIA NIM Health API
  slug: nvidia-nim-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nvidia-nim/openapi/nvidia-nim-health-api-openapi.yml
- filename: nvidia-nim-biology-api-openapi.yml
  format: yaml
  label: NVIDIA NIM Biology (BioNeMo) API
  slug: nvidia-nim-biology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nvidia-nim/openapi/nvidia-nim-biology-api-openapi.yml
- filename: nvidia-nim-asr-api-openapi.yml
  format: yaml
  label: NVIDIA NIM ASR API
  slug: nvidia-nim-asr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nvidia-nim/openapi/nvidia-nim-asr-api-openapi.yml
- filename: nvidia-nim-images-api-openapi.yml
  format: yaml
  label: NVIDIA NIM Images API
  slug: nvidia-nim-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nvidia-nim/openapi/nvidia-nim-images-api-openapi.yml
- filename: nvidia-nim-tts-api-openapi.yml
  format: yaml
  label: NVIDIA NIM TTS API
  slug: nvidia-nim-tts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nvidia-nim/openapi/nvidia-nim-tts-api-openapi.yml
- filename: nvidia-nim-chat-completions-api-openapi.yml
  format: yaml
  label: NVIDIA NIM Chat Completions API
  slug: nvidia-nim-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nvidia-nim/openapi/nvidia-nim-chat-completions-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: nvidia.com
  spf: true
hosts:
- cert_expires: May 13 23:59:59 2027 GMT
  host: www.nvidia.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: May 13 23:59:59 2027 GMT
  host: build.nvidia.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: May 13 23:59:59 2027 GMT
  host: docs.nvidia.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: NVIDIA NIM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NVIDIA NIM, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: NVIDIA NIM
provider_slug: nvidia-nim
slug: nvidia-nim-domain-security
source_filename: nvidia-nim-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nvidia.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 23:59:59 2027 GMT\n  hsts: false\n- host: build.nvidia.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 23:59:59 2027 GMT\n  hsts: false\n- host: docs.nvidia.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nvidia.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nvidia-nim/security/nvidia-nim-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Inference
- Microservices
- LLM
- Foundation Models
- GPU
- Kubernetes
- NVIDIA
- OpenAI-Compatible
---
