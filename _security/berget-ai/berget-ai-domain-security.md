---
api_specs:
- filename: berget-ai-audio-api-openapi.yml
  format: yaml
  label: Berget AI Audio API
  slug: berget-ai-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berget-ai/openapi/berget-ai-audio-api-openapi.yml
- filename: berget-ai-embeddings-api-openapi.yml
  format: yaml
  label: Berget AI Embeddings API
  slug: berget-ai-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berget-ai/openapi/berget-ai-embeddings-api-openapi.yml
- filename: berget-ai-models-api-openapi.yml
  format: yaml
  label: Berget AI Models API
  slug: berget-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berget-ai/openapi/berget-ai-models-api-openapi.yml
- filename: berget-ai-ocr-api-openapi.yml
  format: yaml
  label: Berget AI OCR API
  slug: berget-ai-ocr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berget-ai/openapi/berget-ai-ocr-api-openapi.yml
- filename: berget-ai-rerank-api-openapi.yml
  format: yaml
  label: Berget AI Rerank API
  slug: berget-ai-rerank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berget-ai/openapi/berget-ai-rerank-api-openapi.yml
- filename: berget-ai-system-one-api-openapi.yml
  format: yaml
  label: Berget AI System One API
  slug: berget-ai-system-one-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berget-ai/openapi/berget-ai-system-one-api-openapi.yml
- filename: berget-ai-chat-completions-api-openapi.yml
  format: yaml
  label: Berget AI Chat Completions API
  slug: berget-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berget-ai/openapi/berget-ai-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: berget.ai
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 17 11:40:15 2027 GMT
  host: berget.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 13:36:14 2027 GMT
  host: api.berget.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 12:36:39 2027 GMT
  host: api.stage.berget.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Berget AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Berget AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Berget AI
provider_slug: berget-ai
slug: berget-ai-domain-security
source_filename: berget-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: berget.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 11:40:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.berget.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 13:36:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.stage.berget.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 12:36:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: berget.ai\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/berget-ai/security/berget-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Inference
- LLM
- Embeddings
- Speech-to-Text
- OCR
- Sweden
- Data Sovereignty
---
