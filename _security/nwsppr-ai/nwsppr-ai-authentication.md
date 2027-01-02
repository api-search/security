---
anonymous_access: true
api_key_in: []
api_specs:
- filename: nwsppr-ai-agents-api-openapi.yml
  format: yaml
  label: nwsppr Agents API
  slug: nwsppr-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nwsppr-ai/openapi/nwsppr-ai-agents-api-openapi.yml
- filename: nwsppr-ai-nwsppr-api-for-ai-agents-api-openapi.yml
  format: yaml
  label: nwsppr Nwsppr API For AI Agents API
  slug: nwsppr-ai-nwsppr-api-for-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nwsppr-ai/openapi/nwsppr-ai-nwsppr-api-for-ai-agents-api-openapi.yml
- filename: nwsppr-ai-pricing-json-api-openapi.yml
  format: yaml
  label: nwsppr Pricing.json API
  slug: nwsppr-ai-pricing-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nwsppr-ai/openapi/nwsppr-ai-pricing-json-api-openapi.yml
- filename: nwsppr-ai-stories-api-openapi.yml
  format: yaml
  label: nwsppr Stories API
  slug: nwsppr-ai-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nwsppr-ai/openapi/nwsppr-ai-stories-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: nwsppr Authentication
name_suffix: Authentication
oauth_flows: []
overview: nwsppr declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: nwsppr
provider_slug: nwsppr-ai
scheme_count: 3
schemes:
- applies_to:
  - GET /api/agents/top-stories
  - GET /pricing.json
  - POST /api/agents/signup
  - https://mcp.nwsppr.ai/signup
  description: No sign-in for today's top stories, plans and agent-started signup.
  name: none
  type: none
- applies_to:
  - GET /api/v1/stories
  - GET /api/v1
  description: HTTP 402 with a PAYMENT-REQUIRED header (x402 v2, base64 JSON); pay $0.04 in USDC on eip155:8453 and retry with PAYMENT-SIGNATURE. The reply carries PAYMENT-RESPONSE with the settlement receipt.
  name: x402
  observed:
    status: 402
    url: https://www.nwsppr.ai/api/v1/stories
  type: payment
- applies_to:
  - https://mcp.nwsppr.ai/mcp
  bearer: 'Authorization: Bearer <token>'
  client_type: 'public (token_endpoint_auth_methods_supported: none)'
  dynamic_client_registration: https://mcp.nwsppr.ai/register
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.nwsppr.ai/authorize
      pkce: S256
      scopes:
        read: Read one company's paper
      tokenUrl: https://mcp.nwsppr.ai/token
  metadata: https://mcp.nwsppr.ai/.well-known/oauth-authorization-server
  name: oauth2
  type: oauth2
slug: nwsppr-ai-authentication
source_filename: nwsppr-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.nwsppr.ai/auth.md\ndocs: https://www.nwsppr.ai/auth.md\nschemes:\n- name: none\n  type: none\n  applies_to:\n  - GET /api/agents/top-stories\n  - GET /pricing.json\n  - POST /api/agents/signup\n  - https://mcp.nwsppr.ai/signup\n  description: No sign-in for today's top stories, plans and agent-started signup.\n- name: x402\n  type: payment\n  applies_to:\n  - GET /api/v1/stories\n  - GET /api/v1\n  description: HTTP 402 with a PAYMENT-REQUIRED header (x402 v2, base64 JSON); pay $0.04 in USDC on eip155:8453 and retry with PAYMENT-SIGNATURE. The reply carries PAYMENT-RESPONSE with the settlement receipt.\n  observed:\n    url: https://www.nwsppr.ai/api/v1/stories\n    status: 402\n- name: oauth2\n  type: oauth2\n  applies_to:\n  - https://mcp.nwsppr.ai/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.nwsppr.ai/authorize\n      tokenUrl: https://mcp.nwsppr.ai/token\n      pkce: S256\n    \
  \  scopes:\n        read: Read one company's paper\n  dynamic_client_registration: https://mcp.nwsppr.ai/register\n  client_type: 'public (token_endpoint_auth_methods_supported: none)'\n  bearer: 'Authorization: Bearer <token>'\n  metadata: https://mcp.nwsppr.ai/.well-known/oauth-authorization-server\nnote: The OpenAPI declares no securitySchemes; this profile is read from auth.md and the OAuth metadata the provider serves.\n"
source_yaml_url: https://artifacts.apis.io/nwsppr-ai/authentication/nwsppr-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- News
- Media Monitoring
- Competitive Intelligence
- Marketing
- MCP
- x402
- AI Agents
---
