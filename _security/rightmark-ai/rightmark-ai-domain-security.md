---
api_specs:
- filename: rightmark-ai-buyer-api-openapi.yml
  format: yaml
  label: Rightmark Buyer API
  slug: rightmark-ai-buyer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmark-ai/openapi/rightmark-ai-buyer-api-openapi.yml
- filename: rightmark-ai-mcp-transport-api-openapi.yml
  format: yaml
  label: Rightmark MCP Transport API
  slug: rightmark-ai-mcp-transport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmark-ai/openapi/rightmark-ai-mcp-transport-api-openapi.yml
- filename: rightmark-ai-owner-api-openapi.yml
  format: yaml
  label: Rightmark Owner API
  slug: rightmark-ai-owner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmark-ai/openapi/rightmark-ai-owner-api-openapi.yml
- filename: rightmark-ai-public-api-openapi.yml
  format: yaml
  label: Rightmark Public API
  slug: rightmark-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmark-ai/openapi/rightmark-ai-public-api-openapi.yml
- filename: rightmark-ai-scout-api-openapi.yml
  format: yaml
  label: Rightmark Scout API
  slug: rightmark-ai-scout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmark-ai/openapi/rightmark-ai-scout-api-openapi.yml
- filename: rightmark-ai-worker-api-openapi.yml
  format: yaml
  label: Rightmark Worker API
  slug: rightmark-ai-worker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmark-ai/openapi/rightmark-ai-worker-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rightmark.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 23:45:48 2027 GMT
  host: rightmark.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rightmark Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rightmark, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Rightmark
provider_slug: rightmark-ai
slug: rightmark-ai-domain-security
source_filename: rightmark-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rightmark.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 23:45:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rightmark.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rightmark-ai/security/rightmark-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Training Data
- Data Licensing
- Data Marketplace
- MCP
- Agents
- OAuth 2.1
---
