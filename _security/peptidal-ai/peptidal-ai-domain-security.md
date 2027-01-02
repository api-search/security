---
api_specs:
- filename: peptidal-ai-health-json-api-openapi.yml
  format: yaml
  label: Peptidal Health.json API
  slug: peptidal-ai-health-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peptidal-ai/openapi/peptidal-ai-health-json-api-openapi.yml
- filename: peptidal-ai-mcp-api-openapi.yml
  format: yaml
  label: Peptidal MCP API
  slug: peptidal-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peptidal-ai/openapi/peptidal-ai-mcp-api-openapi.yml
- filename: peptidal-ai-well-known-api-openapi.yml
  format: yaml
  label: Peptidal .well Known API
  slug: peptidal-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peptidal-ai/openapi/peptidal-ai-well-known-api-openapi.yml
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
  domain: peptidal.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 16:27:24 2027 GMT
  host: peptidal.ai
  hsts: false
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
name: Peptidal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Peptidal, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Peptidal
provider_slug: peptidal-ai
slug: peptidal-ai-domain-security
source_filename: peptidal-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: peptidal.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 16:27:24 2027 GMT\n  hsts: false\ndomains:\n- domain: peptidal.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/peptidal-ai/security/peptidal-ai-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
- Peptides
- Pharmaceuticals
- Regulatory Compliance
- MCP
- A2A
- Agentic Commerce
- x402
---
