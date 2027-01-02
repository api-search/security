---
api_specs:
- filename: getissuer-ai-events-api-openapi.yml
  format: yaml
  label: Allooloo Issuer Events API
  slug: getissuer-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getissuer-ai/openapi/getissuer-ai-events-api-openapi.yml
- filename: getissuer-ai-facts-json-api-openapi.yml
  format: yaml
  label: Allooloo Issuer Facts.json API
  slug: getissuer-ai-facts-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getissuer-ai/openapi/getissuer-ai-facts-json-api-openapi.yml
- filename: getissuer-ai-llms-txt-api-openapi.yml
  format: yaml
  label: Allooloo Issuer Llms.txt API
  slug: getissuer-ai-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getissuer-ai/openapi/getissuer-ai-llms-txt-api-openapi.yml
- filename: getissuer-ai-mcp-api-openapi.yml
  format: yaml
  label: Allooloo Issuer MCP API
  slug: getissuer-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getissuer-ai/openapi/getissuer-ai-mcp-api-openapi.yml
- filename: getissuer-ai-nodes-json-api-openapi.yml
  format: yaml
  label: Allooloo Issuer Nodes.json API
  slug: getissuer-ai-nodes-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getissuer-ai/openapi/getissuer-ai-nodes-json-api-openapi.yml
- filename: getissuer-ai-record-api-openapi.yml
  format: yaml
  label: Allooloo Issuer Record API
  slug: getissuer-ai-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getissuer-ai/openapi/getissuer-ai-record-api-openapi.yml
- filename: getissuer-ai-well-known-api-openapi.yml
  format: yaml
  label: Allooloo Issuer .well Known API
  slug: getissuer-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getissuer-ai/openapi/getissuer-ai-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: getissuer.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 19:36:40 2027 GMT
  host: getissuer.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Allooloo Issuer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Allooloo Issuer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Allooloo Issuer
provider_slug: getissuer-ai
slug: getissuer-ai-domain-security
source_filename: getissuer-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getissuer.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 19:36:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: getissuer.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getissuer-ai/security/getissuer-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Capital Markets
- Financial Data
- MCP
- AI Agents
- Issuer Data
- x402
- Know Your Product
---
