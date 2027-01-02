---
anonymous_access: true
api_key_in: []
api_specs:
- filename: quickads-ai-public-docs-openapi.yml
  format: yaml
  label: QuickAds Public Documentation API
  slug: public-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickads-ai/openapi/quickads-ai-public-docs-openapi.yml
- filename: quickads-ai-public-offers-openapi.yml
  format: yaml
  label: QuickAds Public Software-Plan Catalogue API
  slug: public-software-plan-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickads-ai/openapi/quickads-ai-public-offers-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: QuickAds Authentication
name_suffix: Authentication
oauth_flows: []
overview: QuickAds declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: QuickAds
provider_slug: quickads-ai
scheme_count: 2
schemes:
- applies_to:
  - https://app.quickads.ai/api/public-docs
  - https://app.quickads.ai/api/public-offers
  - https://app.quickads.ai/api/public-docs-mcp
  name: none
  note: Credentials are unnecessary and confer no additional access through these namespaces.
  type: none
- applies_to:
  - https://api.brandbooster.ai/mcp-discover
  - https://api.brandbooster.ai/mcp-quickads
  - https://api.brandbooster.ai/mcp
  bearer_methods:
  - header
  dynamic_client_registration: https://api.brandbooster.ai/register
  flows:
    authorizationCode:
      authorizationUrl: https://api.brandbooster.ai/authorize
      refreshUrl: https://api.brandbooster.ai/token
      scopes:
        mcp: MCP access
      tokenUrl: https://api.brandbooster.ai/token
  name: QuickAds OAuth 2.1
  note: Sign in with a QuickAds account when the MCP client opens the browser; no API key needed.
  pkce: S256
  revocation: https://api.brandbooster.ai/revoke
  type: oauth2
slug: quickads-ai-authentication
source_filename: quickads-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.quickads.ai/developers + https://app.quickads.ai/api-policy.md + https://api.brandbooster.ai/.well-known/oauth-authorization-server\ndocs: https://www.quickads.ai/mcp\nschemes:\n- name: none\n  type: none\n  applies_to:\n  - https://app.quickads.ai/api/public-docs\n  - https://app.quickads.ai/api/public-offers\n  - https://app.quickads.ai/api/public-docs-mcp\n  note: Credentials are unnecessary and confer no additional access through these namespaces.\n- name: QuickAds OAuth 2.1\n  type: oauth2\n  applies_to:\n  - https://api.brandbooster.ai/mcp-discover\n  - https://api.brandbooster.ai/mcp-quickads\n  - https://api.brandbooster.ai/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.brandbooster.ai/authorize\n      tokenUrl: https://api.brandbooster.ai/token\n      refreshUrl: https://api.brandbooster.ai/token\n      scopes:\n        mcp: MCP access\n  pkce: S256\n  dynamic_client_registration:\
  \ https://api.brandbooster.ai/register\n  revocation: https://api.brandbooster.ai/revoke\n  bearer_methods:\n  - header\n  note: Sign in with a QuickAds account when the MCP client opens the browser; no API key needed.\n"
source_yaml_url: https://artifacts.apis.io/quickads-ai/authentication/quickads-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Advertising
- Ad Creative
- Generative AI
- Marketing
- MCP
- Video
- Ad Library
---
