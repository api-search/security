---
api_specs:
- filename: probe402-com-badge-api-openapi.yml
  format: yaml
  label: probe402 Badge API
  slug: probe402-com-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probe402-com/openapi/probe402-com-badge-api-openapi.yml
- filename: probe402-com-chain-api-openapi.yml
  format: yaml
  label: probe402 Chain API
  slug: probe402-com-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probe402-com/openapi/probe402-com-chain-api-openapi.yml
- filename: probe402-com-coverage-api-openapi.yml
  format: yaml
  label: probe402 Coverage API
  slug: probe402-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probe402-com/openapi/probe402-com-coverage-api-openapi.yml
- filename: probe402-com-grade-api-openapi.yml
  format: yaml
  label: probe402 Grade API
  slug: probe402-com-grade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probe402-com/openapi/probe402-com-grade-api-openapi.yml
- filename: probe402-com-history-api-openapi.yml
  format: yaml
  label: probe402 History API
  slug: probe402-com-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probe402-com/openapi/probe402-com-history-api-openapi.yml
- filename: probe402-com-mcp-api-openapi.yml
  format: yaml
  label: probe402 MCP API
  slug: probe402-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probe402-com/openapi/probe402-com-mcp-api-openapi.yml
- filename: probe402-com-networks-api-openapi.yml
  format: yaml
  label: probe402 Networks API
  slug: probe402-com-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probe402-com/openapi/probe402-com-networks-api-openapi.yml
- filename: probe402-com-rubric-api-openapi.yml
  format: yaml
  label: probe402 Rubric API
  slug: probe402-com-rubric-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probe402-com/openapi/probe402-com-rubric-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: probe402.com
  spf: true
hosts:
- cert_expires: Jan 17 07:59:30 2027 GMT
  host: probe402.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: probe402 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for probe402, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: probe402
provider_slug: probe402-com
slug: probe402-com-domain-security
source_filename: probe402-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: probe402.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 07:59:30 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: probe402.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/probe402-com/security/probe402-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Machine Commerce
- Measurements
- Evidence
- Independent
- Payments
---
