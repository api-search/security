---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pubfi-ai-account-routes-api-openapi.yml
  format: yaml
  label: PubFi Account Routes API
  slug: pubfi-ai-account-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-account-routes-api-openapi.yml
- filename: pubfi-ai-capabilities-api-openapi.yml
  format: yaml
  label: PubFi Capabilities API
  slug: pubfi-ai-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-capabilities-api-openapi.yml
- filename: pubfi-ai-credit-auto-reload-routes-api-openapi.yml
  format: yaml
  label: PubFi Credit Auto Reload Routes API
  slug: pubfi-ai-credit-auto-reload-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-credit-auto-reload-routes-api-openapi.yml
- filename: pubfi-ai-docs-api-openapi.yml
  format: yaml
  label: PubFi Docs API
  slug: pubfi-ai-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-docs-api-openapi.yml
- filename: pubfi-ai-health-api-openapi.yml
  format: yaml
  label: PubFi Health API
  slug: pubfi-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-health-api-openapi.yml
- filename: pubfi-ai-mcp-api-openapi.yml
  format: yaml
  label: PubFi MCP API
  slug: pubfi-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-mcp-api-openapi.yml
- filename: pubfi-ai-operation-pricing-inventory-api-openapi.yml
  format: yaml
  label: PubFi Operation Pricing Inventory API
  slug: pubfi-ai-operation-pricing-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-operation-pricing-inventory-api-openapi.yml
- filename: pubfi-ai-registry-v2-api-openapi.yml
  format: yaml
  label: PubFi Registry v2 API
  slug: pubfi-ai-registry-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-registry-v2-api-openapi.yml
- filename: pubfi-ai-status-routes-api-openapi.yml
  format: yaml
  label: PubFi Status::routes API
  slug: pubfi-ai-status-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-status-routes-api-openapi.yml
- filename: pubfi-ai-usage-corrections-api-openapi.yml
  format: yaml
  label: PubFi Usage Corrections API
  slug: pubfi-ai-usage-corrections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-usage-corrections-api-openapi.yml
- filename: pubfi-ai-x402-offer-receipt-api-openapi.yml
  format: yaml
  label: PubFi X402 Offer Receipt API
  slug: pubfi-ai-x402-offer-receipt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-x402-offer-receipt-api-openapi.yml
auth_types: []
description: Authentication schemes for PubFi
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PubFi Authentication
name_suffix: Authentication
oauth_flows: []
overview: PubFi declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PubFi
provider_slug: pubfi-ai
scheme_count: 2
schemes:
- evidence: Use the API key as a Bearer credential
  header: Authorization
  how_to_obtain: Human creates an API key in the PubFi Dashboard and copies the secret.
  location: header
  name: PubFi API key
  type: http-bearer
- authorize_url: https://mcp.pubfi.ai/oauth/authorize
  evidence: Protected hosted MCP tools accept one PubFi API key or one valid PubFi MCP OAuth access token.
  flows:
  - authorization_code
  how_to_obtain: Client follows the .well-known/oauth-protected-resource metadata to discover the authorization server and performs the advertised OAuth flow.
  name: PubFi MCP OAuth
  scopes:
  - mcp:tools
  type: oauth2
slug: pubfi-ai-authentication
source_filename: pubfi-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://mcp.pubfi.ai/.well-known/oauth-protected-resource
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://mcp.pubfi.ai/.well-known/oauth-protected-resource\nsources:\n- https://mcp.pubfi.ai/.well-known/oauth-protected-resource\n- https://mcp.pubfi.ai/.well-known/oauth-authorization-server\n- https://pubfi.ai/auth.md\n- https://api.pubfi.ai/reference#tag/mcp/GET/.well-known/oauth-protected-resource\ndescription: Authentication schemes for PubFi\nschemes:\n- type: http-bearer\n  name: PubFi API key\n  evidence: Use the API key as a Bearer credential\n  location: header\n  header: Authorization\n  how_to_obtain: Human creates an API key in the PubFi Dashboard and copies the secret.\n- type: oauth2\n  name: PubFi MCP OAuth\n  evidence: Protected hosted MCP tools accept one PubFi API key or one valid PubFi MCP OAuth access token.\n  flows:\n  - authorization_code\n  authorize_url: https://mcp.pubfi.ai/oauth/authorize\n  scopes:\n  - mcp:tools\n  how_to_obtain: Client follows the\
  \ .well-known/oauth-protected-resource metadata to discover the authorization server and performs the advertised\n    OAuth flow.\ndocs: https://mcp.pubfi.ai/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/pubfi-ai/authentication/pubfi-ai-authentication.yml
summary_line: 2 schemes
tags:
- Cryptocurrency
- Data
- Artificial Intelligence
- Agent-Native
---
