---
api_specs:
- filename: getkin-io-check-checkout-api-openapi.yml
  format: yaml
  label: GetKin Check Checkout API
  slug: getkin-io-check-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getkin-io/openapi/getkin-io-check-checkout-api-openapi.yml
- filename: getkin-io-check-mcp-server-api-openapi.yml
  format: yaml
  label: GetKin Check Mcp Server API
  slug: getkin-io-check-mcp-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getkin-io/openapi/getkin-io-check-mcp-server-api-openapi.yml
- filename: getkin-io-check-page-api-openapi.yml
  format: yaml
  label: GetKin Check Page API
  slug: getkin-io-check-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getkin-io/openapi/getkin-io-check-page-api-openapi.yml
- filename: getkin-io-check-payee-api-openapi.yml
  format: yaml
  label: GetKin Check Payee API
  slug: getkin-io-check-payee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getkin-io/openapi/getkin-io-check-payee-api-openapi.yml
- filename: getkin-io-check-x402-endpoint-api-openapi.yml
  format: yaml
  label: GetKin Check X402 Endpoint API
  slug: getkin-io-check-x402-endpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getkin-io/openapi/getkin-io-check-x402-endpoint-api-openapi.yml
- filename: getkin-io-report-missing-api-openapi.yml
  format: yaml
  label: GetKin Report Missing API
  slug: getkin-io-report-missing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getkin-io/openapi/getkin-io-report-missing-api-openapi.yml
- filename: getkin-io-scan-tool-definitions-api-openapi.yml
  format: yaml
  label: GetKin Scan Tool Definitions API
  slug: getkin-io-scan-tool-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getkin-io/openapi/getkin-io-scan-tool-definitions-api-openapi.yml
- filename: getkin-io-verify-report-api-openapi.yml
  format: yaml
  label: GetKin Verify Report API
  slug: getkin-io-verify-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getkin-io/openapi/getkin-io-verify-report-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getkin.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 14 12:52:30 2027 GMT
  host: getkin.io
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
name: GetKin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GetKin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: GetKin
provider_slug: getkin-io
slug: getkin-io-domain-security
source_filename: getkin-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getkin.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 12:52:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: getkin.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getkin-io/security/getkin-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- AI Agents
- MCP
- Security
- Trust
- x402
- Payments
- Prompt Injection
---
