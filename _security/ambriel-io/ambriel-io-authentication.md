---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ambriel-io-aml-api-openapi.yml
  format: yaml
  label: Ambriel Aml API
  slug: ambriel-io-aml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambriel-io/openapi/ambriel-io-aml-api-openapi.yml
- filename: ambriel-io-fraud-api-openapi.yml
  format: yaml
  label: Ambriel Fraud API
  slug: ambriel-io-fraud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambriel-io/openapi/ambriel-io-fraud-api-openapi.yml
- filename: ambriel-io-kyb-api-openapi.yml
  format: yaml
  label: Ambriel Kyb API
  slug: ambriel-io-kyb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambriel-io/openapi/ambriel-io-kyb-api-openapi.yml
- filename: ambriel-io-kyc-api-openapi.yml
  format: yaml
  label: Ambriel Kyc API
  slug: ambriel-io-kyc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambriel-io/openapi/ambriel-io-kyc-api-openapi.yml
- filename: ambriel-io-lookup-api-api-openapi.yml
  format: yaml
  label: Ambriel Lookup API
  slug: ambriel-io-lookup-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambriel-io/openapi/ambriel-io-lookup-api-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Ambriel Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ambriel declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Ambriel
provider_slug: ambriel-io
scheme_count: 2
schemes:
- description: Organization API key created in the dashboard under Settings → API Keys; multiple active keys allow zero-downtime rotation. Send it as the x-api-key header on every API request — never expose it in frontend code.
  evidence: openapi/ambriel-io-openapi.yml components.parameters.api-key (required header x-api-key)
  in: header
  name: apiKey
  parameter: x-api-key
  surface: REST API https://api.ambriel.io
  type: apiKey
- authorization_endpoint: https://mcp.ambriel.io/oauth/authorize
  description: Ambriel's MCP server uses OAuth for authentication; tokens are scoped to the user and org.
  dynamic_client_registration: true
  flows:
  - authorizationCode
  name: mcpOAuth
  pkce: true
  registration_endpoint: https://mcp.ambriel.io/oauth/register
  scopes:
  - mcp:use
  surface: MCP server https://mcp.ambriel.io/compliance
  token_endpoint: https://mcp.ambriel.io/oauth/token
  type: oauth2
slug: ambriel-io-authentication
source_filename: ambriel-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://docs.ambriel.io/docs/ui/integration/quickstart\n- https://docs.ambriel.io/docs/ui/agents\n- https://mcp.ambriel.io/.well-known/oauth-authorization-server\ndocs: https://docs.ambriel.io/docs/ui/integration/quickstart\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  surface: REST API https://api.ambriel.io\n  description: Organization API key created in the dashboard under Settings → API Keys; multiple active keys allow zero-downtime rotation. Send it as the x-api-key header on every API request — never expose it in frontend code.\n  evidence: openapi/ambriel-io-openapi.yml components.parameters.api-key (required header x-api-key)\n- name: mcpOAuth\n  type: oauth2\n  flows:\n  - authorizationCode\n  pkce: true\n  dynamic_client_registration: true\n  surface: MCP server https://mcp.ambriel.io/compliance\n  authorization_endpoint: https://mcp.ambriel.io/oauth/authorize\n  token_endpoint:\
  \ https://mcp.ambriel.io/oauth/token\n  registration_endpoint: https://mcp.ambriel.io/oauth/register\n  scopes:\n  - mcp:use\n  description: Ambriel's MCP server uses OAuth for authentication; tokens are scoped to the user and org.\nwebhook_signing:\n  header: X-Ambriel-Signature\n  algorithm: HMAC-SHA256 over \"<timestamp>.<raw body>\"\n  docs: https://docs.ambriel.io/docs/ui/kyc/webhooks\n"
source_yaml_url: https://artifacts.apis.io/ambriel-io/authentication/ambriel-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Fraud Prevention
- AML
- KYC
- KYB
- Identity Verification
- Compliance
- Sanctions Screening
- MCP
---
