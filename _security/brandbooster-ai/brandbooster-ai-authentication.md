---
anonymous_access: true
api_key_in: []
api_specs:
- filename: brandbooster-ai-documents-api-openapi.yml
  format: yaml
  label: QuickAds Documents API
  slug: brandbooster-ai-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandbooster-ai/openapi/brandbooster-ai-documents-api-openapi.yml
- filename: brandbooster-ai-offers-api-openapi.yml
  format: yaml
  label: QuickAds Offers API
  slug: brandbooster-ai-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandbooster-ai/openapi/brandbooster-ai-offers-api-openapi.yml
- filename: brandbooster-ai-public-docs-api-openapi.yml
  format: yaml
  label: QuickAds Public Docs API
  slug: brandbooster-ai-public-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandbooster-ai/openapi/brandbooster-ai-public-docs-api-openapi.yml
- filename: brandbooster-ai-public-offers-api-openapi.yml
  format: yaml
  label: QuickAds Public Offers API
  slug: brandbooster-ai-public-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandbooster-ai/openapi/brandbooster-ai-public-offers-api-openapi.yml
- filename: brandbooster-ai-openapi-json-api-openapi.yml
  format: yaml
  label: QuickAds Openapi.json API
  slug: brandbooster-ai-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandbooster-ai/openapi/brandbooster-ai-openapi-json-api-openapi.yml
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
provider_slug: brandbooster-ai
scheme_count: 2
schemes:
- applies_to:
  - https://api.brandbooster.ai/mcp
  - https://api.brandbooster.ai/mcp-quickads
  - https://api.brandbooster.ai/mcp-discover
  bearer_methods:
  - header
  dynamic_client_registration: https://api.brandbooster.ai/register
  flows:
    authorizationCode:
      authorizationUrl: https://api.brandbooster.ai/authorize
      refreshUrl: https://api.brandbooster.ai/token
      scopes:
        mcp: broad scope; not read-only or per-tool
      tokenUrl: https://api.brandbooster.ai/token
  name: QuickAds OAuth (MCP)
  pkce: S256
  revocation_endpoint: https://api.brandbooster.ai/revoke
  token_endpoint_auth_methods:
  - client_secret_post
  - client_secret_basic
  type: oauth2
- applies_to:
  - https://app.quickads.ai/api/public-docs
  - https://app.quickads.ai/api/public-offers
  - https://app.quickads.ai/api/public-docs-mcp
  name: Anonymous public read
  type: none
slug: brandbooster-ai-authentication
source_filename: brandbooster-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://app.quickads.ai/auth.md\n- https://api.brandbooster.ai/.well-known/oauth-authorization-server\n- https://api.brandbooster.ai/.well-known/oauth-protected-resource/mcp\n- https://app.quickads.ai/api-policy.md\ndocs: https://app.quickads.ai/auth.md\nschemes:\n- name: QuickAds OAuth (MCP)\n  type: oauth2\n  applies_to:\n  - https://api.brandbooster.ai/mcp\n  - https://api.brandbooster.ai/mcp-quickads\n  - https://api.brandbooster.ai/mcp-discover\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.brandbooster.ai/authorize\n      tokenUrl: https://api.brandbooster.ai/token\n      refreshUrl: https://api.brandbooster.ai/token\n      scopes:\n        mcp: broad scope; not read-only or per-tool\n  pkce: S256\n  dynamic_client_registration: https://api.brandbooster.ai/register\n  token_endpoint_auth_methods:\n  - client_secret_post\n  - client_secret_basic\n  revocation_endpoint: https://api.brandbooster.ai/revoke\n\
  \  bearer_methods:\n  - header\n- name: Anonymous public read\n  type: none\n  applies_to:\n  - https://app.quickads.ai/api/public-docs\n  - https://app.quickads.ai/api/public-offers\n  - https://app.quickads.ai/api/public-docs-mcp\napi_keys: 'none; auth.md: metadata does not advertise API-key issuance or an unattended account-signup flow'\n"
source_yaml_url: https://artifacts.apis.io/brandbooster-ai/authentication/brandbooster-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Advertising
- Ad Creative
- Generative AI
- Video Ads
- Marketing
- MCP
- Ad Intelligence
---
