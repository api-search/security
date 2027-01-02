---
api_specs:
- filename: munito-ai-audio-api-openapi.yml
  format: yaml
  label: Munito AI Audio API
  slug: munito-ai-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-audio-api-openapi.yml
- filename: munito-ai-completions-api-openapi.yml
  format: yaml
  label: Munito AI Completions API
  slug: munito-ai-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-completions-api-openapi.yml
- filename: munito-ai-decisions-api-openapi.yml
  format: yaml
  label: Munito AI Decisions API
  slug: munito-ai-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-decisions-api-openapi.yml
- filename: munito-ai-embeddings-api-openapi.yml
  format: yaml
  label: Munito AI Embeddings API
  slug: munito-ai-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-embeddings-api-openapi.yml
- filename: munito-ai-messages-api-openapi.yml
  format: yaml
  label: Munito AI Messages API
  slug: munito-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-messages-api-openapi.yml
- filename: munito-ai-models-api-openapi.yml
  format: yaml
  label: Munito AI Models API
  slug: munito-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-models-api-openapi.yml
- filename: munito-ai-ocr-api-openapi.yml
  format: yaml
  label: Munito AI OCR API
  slug: munito-ai-ocr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-ocr-api-openapi.yml
- filename: munito-ai-responses-api-openapi.yml
  format: yaml
  label: Munito AI Responses API
  slug: munito-ai-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-responses-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: munito.ai
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 14:49:25 2027 GMT
  host: munito.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Munito AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Munito AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Munito AI
provider_slug: munito-ai
slug: munito-ai-domain-security
source_filename: munito-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: munito.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 14:49:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: munito.ai\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/munito-ai/security/munito-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Inference
- Open Source
- GDPR
- LLM
- Sandbox
- Europe
- GPU
- Y Combinator
---
