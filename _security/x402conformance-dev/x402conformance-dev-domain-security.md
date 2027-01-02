---
api_specs:
- filename: x402conformance-dev-agent-api-openapi.yml
  format: yaml
  label: x402 Conformance Agent API
  slug: x402conformance-dev-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-agent-api-openapi.yml
- filename: x402conformance-dev-authorize-api-openapi.yml
  format: yaml
  label: x402 Conformance Authorize API
  slug: x402conformance-dev-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-authorize-api-openapi.yml
- filename: x402conformance-dev-check-api-openapi.yml
  format: yaml
  label: x402 Conformance Check API
  slug: x402conformance-dev-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-check-api-openapi.yml
- filename: x402conformance-dev-full-run-api-openapi.yml
  format: yaml
  label: x402 Conformance Full Run API
  slug: x402conformance-dev-full-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-full-run-api-openapi.yml
- filename: x402conformance-dev-healthz-api-openapi.yml
  format: yaml
  label: x402 Conformance Healthz API
  slug: x402conformance-dev-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-healthz-api-openapi.yml
- filename: x402conformance-dev-llms-txt-api-openapi.yml
  format: yaml
  label: x402 Conformance Llms.txt API
  slug: x402conformance-dev-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-llms-txt-api-openapi.yml
- filename: x402conformance-dev-mcp-api-openapi.yml
  format: yaml
  label: x402 Conformance MCP API
  slug: x402conformance-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-mcp-api-openapi.yml
- filename: x402conformance-dev-monitor-api-openapi.yml
  format: yaml
  label: x402 Conformance Monitor API
  slug: x402conformance-dev-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-monitor-api-openapi.yml
- filename: x402conformance-dev-oauth-api-openapi.yml
  format: yaml
  label: x402 Conformance OAuth API
  slug: x402conformance-dev-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-oauth-api-openapi.yml
- filename: x402conformance-dev-openapi-json-api-openapi.yml
  format: yaml
  label: x402 Conformance Openapi.json API
  slug: x402conformance-dev-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-openapi-json-api-openapi.yml
- filename: x402conformance-dev-register-api-openapi.yml
  format: yaml
  label: x402 Conformance Register API
  slug: x402conformance-dev-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-register-api-openapi.yml
- filename: x402conformance-dev-stats-api-openapi.yml
  format: yaml
  label: x402 Conformance Stats API
  slug: x402conformance-dev-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-stats-api-openapi.yml
- filename: x402conformance-dev-token-api-openapi.yml
  format: yaml
  label: x402 Conformance Token API
  slug: x402conformance-dev-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-token-api-openapi.yml
- filename: x402conformance-dev-well-known-api-openapi.yml
  format: yaml
  label: x402 Conformance .well Known API
  slug: x402conformance-dev-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-29'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: x402conformance.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 18 11:34:34 2027 GMT
  host: mcp.x402conformance.dev
  hsts: null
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
name: x402 Conformance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for x402 Conformance, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: x402 Conformance
provider_slug: x402conformance-dev
slug: x402conformance-dev-domain-security
source_filename: x402conformance-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mcp.x402conformance.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 11:34:34 2027 GMT\n  hsts: null\ndomains:\n- domain: x402conformance.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/x402conformance-dev/security/x402conformance-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Agentic Commerce
- Conformance
- HTTP 402
- MCP
- Open Source
- Payments
- Testing
- x402
---
