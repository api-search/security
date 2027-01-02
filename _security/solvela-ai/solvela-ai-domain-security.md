---
api_specs:
- filename: solvela-ai-health-api-openapi.yml
  format: yaml
  label: Solvela Health API
  slug: solvela-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solvela-ai/openapi/solvela-ai-health-api-openapi.yml
- filename: solvela-ai-models-api-openapi.yml
  format: yaml
  label: Solvela Models API
  slug: solvela-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solvela-ai/openapi/solvela-ai-models-api-openapi.yml
- filename: solvela-ai-receipts-api-openapi.yml
  format: yaml
  label: Solvela Receipts API
  slug: solvela-ai-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solvela-ai/openapi/solvela-ai-receipts-api-openapi.yml
- filename: solvela-ai-chat-completions-api-openapi.yml
  format: yaml
  label: Solvela Chat Completions API
  slug: solvela-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solvela-ai/openapi/solvela-ai-chat-completions-api-openapi.yml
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
  domain: solvela.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fly.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 16 15:39:13 2027 GMT
  host: solvela.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 23:28:28 2027 GMT
  host: api.solvela.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 11:48:20 2027 GMT
  host: solvela-gateway.fly.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Solvela Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Solvela, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Solvela
provider_slug: solvela-ai
slug: solvela-ai-domain-security
source_filename: solvela-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: solvela.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 15:39:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.solvela.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 23:28:28 2027 GMT\n  hsts: null\n- host: solvela-gateway.fly.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 11:48:20 2027 GMT\n  hsts: null\ndomains:\n- domain: solvela.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: fly.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf:\
  \ false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/solvela-ai/security/solvela-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Payments
- Artificial Intelligence
- LLM Gateway
- x402
- Solana
- Stablecoins
- AI Agents
- MCP
- A2A
- Agentic Commerce
---
