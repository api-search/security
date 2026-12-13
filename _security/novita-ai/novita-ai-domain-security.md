---
api_specs:
- filename: novita-ai-openai-api-openapi.yml
  format: yaml
  label: Novita AI Openai API
  slug: novita-ai-openai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/novita-ai/openapi/novita-ai-openai-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-10'
    index:
    - alpn:
      - h2
      target: novita.ai
    published: true
  dnssec: false
  domain: novita.ai
  spf: true
hosts:
- cert_expires: Feb 22 00:12:57 2027 GMT
  host: novita.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: api.novita.ai
  hsts: null
  https: true
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Novita AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Novita AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Novita AI
provider_slug: novita-ai
slug: novita-ai-domain-security
source_filename: novita-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: novita.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 00:12:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.novita.ai\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: novita.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: true\n    index:\n    - target: novita.ai\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/novita-ai/security/novita-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- LLM
- Inference
- GPU
- OpenAI-Compatible
- Image Generation
- Video Generation
- Audio
- Embeddings
- Sandbox
- MCP
- A2A
---
