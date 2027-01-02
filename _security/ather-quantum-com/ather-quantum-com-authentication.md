---
anonymous_access: true
api_key_in: []
api_specs:
- filename: ather-quantum-com-adoption-api-openapi.yml
  format: yaml
  label: Quantum Aether Adoption API
  slug: ather-quantum-com-adoption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-adoption-api-openapi.yml
- filename: ather-quantum-com-agent-api-openapi.yml
  format: yaml
  label: Quantum Aether Agent API
  slug: ather-quantum-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-agent-api-openapi.yml
- filename: ather-quantum-com-attestation-api-openapi.yml
  format: yaml
  label: Quantum Aether Attestation API
  slug: ather-quantum-com-attestation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-attestation-api-openapi.yml
- filename: ather-quantum-com-badge-api-openapi.yml
  format: yaml
  label: Quantum Aether Badge API
  slug: ather-quantum-com-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-badge-api-openapi.yml
- filename: ather-quantum-com-crypto-api-openapi.yml
  format: yaml
  label: Quantum Aether Crypto API
  slug: ather-quantum-com-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-crypto-api-openapi.yml
- filename: ather-quantum-com-crypto-check-api-openapi.yml
  format: yaml
  label: Quantum Aether Crypto Check API
  slug: ather-quantum-com-crypto-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-crypto-check-api-openapi.yml
- filename: ather-quantum-com-mcp-api-openapi.yml
  format: yaml
  label: Quantum Aether MCP API
  slug: ather-quantum-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-mcp-api-openapi.yml
- filename: ather-quantum-com-mcp-index-api-openapi.yml
  format: yaml
  label: Quantum Aether Mcp Index API
  slug: ather-quantum-com-mcp-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-mcp-index-api-openapi.yml
- filename: ather-quantum-com-orders-api-openapi.yml
  format: yaml
  label: Quantum Aether Orders API
  slug: ather-quantum-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-orders-api-openapi.yml
- filename: ather-quantum-com-quantum-scan-api-openapi.yml
  format: yaml
  label: Quantum Aether Quantum Scan API
  slug: ather-quantum-com-quantum-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-quantum-scan-api-openapi.yml
- filename: ather-quantum-com-receipts-api-openapi.yml
  format: yaml
  label: Quantum Aether Receipts API
  slug: ather-quantum-com-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-receipts-api-openapi.yml
- filename: ather-quantum-com-scan-api-openapi.yml
  format: yaml
  label: Quantum Aether Scan API
  slug: ather-quantum-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-scan-api-openapi.yml
- filename: ather-quantum-com-well-known-api-openapi.yml
  format: yaml
  label: Quantum Aether .well Known API
  slug: ather-quantum-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-well-known-api-openapi.yml
- filename: ather-quantum-com-x402-api-openapi.yml
  format: yaml
  label: Quantum Aether X402 API
  slug: ather-quantum-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-x402-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Quantum Aether Authentication
name_suffix: Authentication
oauth_flows: []
overview: Quantum Aether declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Quantum Aether
provider_slug: ather-quantum-com
scheme_count: 3
schemes:
- applies_to: free REST endpoints (POST /api/scan, GET/POST /api/v1/scan, data endpoints) and the remote MCP server
  evidence: 'llms.txt: "add https://ather-quantum.com/mcp as a Streamable HTTP MCP server, authentication none"'
  name: none
  type: none
- applies_to: paid SKUs (/api/v1/x402/*, /api/v1/attestation, /api/v1/agent/report/{scan_id}, /api/v1/agent/sector/{sector})
  evidence: x402 v2 exact USDC on Base; discovery manifest https://ather-quantum.com/.well-known/x402
  name: x402
  type: payment
- applies_to: higher rate limits, full exposure history and bulk export
  evidence: 'llms.txt: "API keys get higher limits, full history ... and bulk export"; the key mechanism (header name) is not documented in either contract'
  name: api-key
  type: apiKey
slug: ather-quantum-com-authentication
source_filename: ather-quantum-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://ather-quantum.com/llms.txt; https://ather-quantum.com/.well-known/agent-card.json\nschemes:\n- name: none\n  type: none\n  applies_to: free REST endpoints (POST /api/scan, GET/POST /api/v1/scan, data endpoints) and the remote MCP server\n  evidence: 'llms.txt: \"add https://ather-quantum.com/mcp as a Streamable HTTP MCP server, authentication none\"'\n- name: x402\n  type: payment\n  applies_to: paid SKUs (/api/v1/x402/*, /api/v1/attestation, /api/v1/agent/report/{scan_id}, /api/v1/agent/sector/{sector})\n  evidence: x402 v2 exact USDC on Base; discovery manifest https://ather-quantum.com/.well-known/x402\n- name: api-key\n  type: apiKey\n  applies_to: higher rate limits, full exposure history and bulk export\n  evidence: 'llms.txt: \"API keys get higher limits, full history ... and bulk export\"; the key mechanism (header name) is not documented in either contract'\nagent_card_security_schemes: {}\nnote: Neither OpenAPI\
  \ contract declares securitySchemes.\n"
source_yaml_url: https://artifacts.apis.io/ather-quantum-com/authentication/ather-quantum-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Post-Quantum Cryptography
- TLS
- Security
- Scanning
- MCP
- x402
- A2A
- Compliance
---
