---
api_specs:
- filename: andque-com-ask-api-openapi.yml
  format: yaml
  label: andq Ask API
  slug: andque-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andque-com/openapi/andque-com-ask-api-openapi.yml
- filename: andque-com-gate-api-openapi.yml
  format: yaml
  label: andq Gate API
  slug: andque-com-gate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andque-com/openapi/andque-com-gate-api-openapi.yml
- filename: andque-com-ingredients-api-openapi.yml
  format: yaml
  label: andq Ingredients API
  slug: andque-com-ingredients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andque-com/openapi/andque-com-ingredients-api-openapi.yml
- filename: andque-com-mcp-api-openapi.yml
  format: yaml
  label: andq MCP API
  slug: andque-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andque-com/openapi/andque-com-mcp-api-openapi.yml
- filename: andque-com-weather-api-openapi.yml
  format: yaml
  label: andq Weather API
  slug: andque-com-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andque-com/openapi/andque-com-weather-api-openapi.yml
- filename: andque-com-well-known-api-openapi.yml
  format: yaml
  label: andq .well Known API
  slug: andque-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andque-com/openapi/andque-com-well-known-api-openapi.yml
- filename: andque-com-x402-paid-b2a-streams-api-openapi.yml
  format: yaml
  label: andq x402 Paid B2A Streams API
  slug: andque-com-x402-paid-b2a-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andque-com/openapi/andque-com-x402-paid-b2a-streams-api-openapi.yml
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
  domain: andque.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 00:26:15 2027 GMT
  host: andque.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: andq Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for andq, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: andq
provider_slug: andque-com
slug: andque-com-domain-security
source_filename: andque-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: andque.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 00:26:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: andque.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/andque-com/security/andque-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Japan
- Corporate Registry
- KYB
- Regulatory Data
- MCP
- x402
- Agentic Commerce
- Health
- Supplements
- Open Data
- AI Agents
---
