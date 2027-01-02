---
api_specs:
- filename: masterailabs-com-agents-json-api-openapi.yml
  format: yaml
  label: Master AI Labs Agents.json API
  slug: masterailabs-com-agents-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masterailabs-com/openapi/masterailabs-com-agents-json-api-openapi.yml
- filename: masterailabs-com-mcp-api-openapi.yml
  format: yaml
  label: Master AI Labs MCP API
  slug: masterailabs-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masterailabs-com/openapi/masterailabs-com-mcp-api-openapi.yml
- filename: masterailabs-com-paid-tools-api-openapi.yml
  format: yaml
  label: Master AI Labs paid tools API
  slug: masterailabs-com-paid-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masterailabs-com/openapi/masterailabs-com-paid-tools-api-openapi.yml
- filename: masterailabs-com-store-api-openapi.yml
  format: yaml
  label: Master AI Labs Store API
  slug: masterailabs-com-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masterailabs-com/openapi/masterailabs-com-store-api-openapi.yml
- filename: masterailabs-com-x402-api-openapi.yml
  format: yaml
  label: Master AI Labs X402 API
  slug: masterailabs-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masterailabs-com/openapi/masterailabs-com-x402-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: masterailabs.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 14 06:33:14 2027 GMT
  host: masterailabs.com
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
name: Master AI Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Master AI Labs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Master AI Labs
provider_slug: masterailabs-com
slug: masterailabs-com-domain-security
source_filename: masterailabs-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: masterailabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 06:33:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: masterailabs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/masterailabs-com/security/masterailabs-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Agentic Commerce
- x402
- MCP
- Payments
- USDC
- Small Business
- Automation
- A2A
---
