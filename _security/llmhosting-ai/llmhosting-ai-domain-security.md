---
api_specs:
- filename: llmhosting-ai-gpu-history-csv-api-openapi.yml
  format: yaml
  label: llmhosting-ai Gpu History.csv API
  slug: llmhosting-ai-gpu-history-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llmhosting-ai/openapi/llmhosting-ai-gpu-history-csv-api-openapi.yml
- filename: llmhosting-ai-gpu-history-json-api-openapi.yml
  format: yaml
  label: llmhosting-ai Gpu History.json API
  slug: llmhosting-ai-gpu-history-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llmhosting-ai/openapi/llmhosting-ai-gpu-history-json-api-openapi.yml
- filename: llmhosting-ai-gpu-prices-json-api-openapi.yml
  format: yaml
  label: llmhosting-ai Gpu Prices.json API
  slug: llmhosting-ai-gpu-prices-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llmhosting-ai/openapi/llmhosting-ai-gpu-prices-json-api-openapi.yml
- filename: llmhosting-ai-prices-json-api-openapi.yml
  format: yaml
  label: llmhosting-ai Prices.json API
  slug: llmhosting-ai-prices-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llmhosting-ai/openapi/llmhosting-ai-prices-json-api-openapi.yml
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
  domain: llmhosting.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 25 04:12:37 2027 GMT
  host: llmhosting.ai
  hsts: true
  hsts_max_age: 31536000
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
name: llmhosting-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for llmhosting-ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: llmhosting-ai
provider_slug: llmhosting-ai
slug: llmhosting-ai-domain-security
source_filename: llmhosting-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: llmhosting.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 04:12:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: llmhosting.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/llmhosting-ai/security/llmhosting-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- LLM
- Pricing
- GPU
- Comparison
---
