---
anonymous_access: false
api_key_in: []
api_specs:
- filename: zaymo-custom-actions-api-openapi.yml
  format: yaml
  label: Zaymo Custom Actions API
  slug: zaymo-custom-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaymo/openapi/zaymo-custom-actions-api-openapi.yml
- filename: zaymo-customer-portal-api-openapi.yml
  format: yaml
  label: Zaymo Customer Portal API
  slug: zaymo-customer-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaymo/openapi/zaymo-customer-portal-api-openapi.yml
- filename: zaymo-discounts-api-openapi.yml
  format: yaml
  label: Zaymo Discounts API
  slug: zaymo-discounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaymo/openapi/zaymo-discounts-api-openapi.yml
- filename: zaymo-reactivate-api-openapi.yml
  format: yaml
  label: Zaymo Reactivate API
  slug: zaymo-reactivate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaymo/openapi/zaymo-reactivate-api-openapi.yml
- filename: zaymo-swap-up-api-openapi.yml
  format: yaml
  label: Zaymo Swap Up API
  slug: zaymo-swap-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaymo/openapi/zaymo-swap-up-api-openapi.yml
- filename: zaymo-upsells-api-openapi.yml
  format: yaml
  label: Zaymo Upsells API
  slug: zaymo-upsells-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaymo/openapi/zaymo-upsells-api-openapi.yml
auth_types: []
description: 'Authentication schemes for Zaymo: the API key Zaymo presents to a partner-implemented Custom Integration API, and OAuth sign-in for the remote MCP connector'
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Zaymo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zaymo declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Zaymo
provider_slug: zaymo
scheme_count: 2
schemes:
- applies_to: Zaymo Custom Integration API (Zaymo sends the key to the merchant endpoint)
  evidence: 'All API endpoints should be secured using API key authentication. You will provide Zaymo with an API key, and Zaymo will attach it to all requests to your API using the following header:'
  header: X-Zaymo-API-Key
  location: header
  name: API Key
  type: apiKey
- applies_to: https://app.zaymo.com/api/mcp
  authorization_servers:
  - https://jmrqrbjcewejfeizwrmr.supabase.co/auth/v1
  docs: https://help.zaymo.com/articles/2330747017-mcp-connector-connect-zaymo-to-claude-and-other-ai-assistants
  evidence: There are no API keys involved. You add one address in your assistant's settings, sign in with your normal Zaymo login, and pick an organization to start in.
  mfa_required: true
  name: Zaymo MCP connector OAuth
  protected_resource_metadata: https://app.zaymo.com/.well-known/oauth-protected-resource
  type: oauth2
slug: zaymo-authentication
source_filename: zaymo-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.zaymo.com/api-reference/authentication
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.zaymo.com/api-reference/authentication\nsources:\n- https://docs.zaymo.com/api-reference/authentication\n- https://help.zaymo.com/articles/2330747017-mcp-connector-connect-zaymo-to-claude-and-other-ai-assistants\ndescription: 'Authentication schemes for Zaymo: the API key Zaymo presents to a partner-implemented Custom Integration API, and OAuth sign-in\n  for the remote MCP connector'\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'All API endpoints should be secured using API key authentication. You will provide Zaymo with an API key, and Zaymo will attach it\n    to all requests to your API using the following header:'\n  location: header\n  header: X-Zaymo-API-Key\n  applies_to: Zaymo Custom Integration API (Zaymo sends the key to the merchant endpoint)\n- type: oauth2\n  name: Zaymo MCP connector OAuth\n  applies_to: https://app.zaymo.com/api/mcp\n  evidence:\
  \ There are no API keys involved. You add one address in your assistant's settings, sign in with your normal Zaymo login, and pick an\n    organization to start in.\n  protected_resource_metadata: https://app.zaymo.com/.well-known/oauth-protected-resource\n  authorization_servers:\n  - https://jmrqrbjcewejfeizwrmr.supabase.co/auth/v1\n  mfa_required: true\n  docs: https://help.zaymo.com/articles/2330747017-mcp-connector-connect-zaymo-to-claude-and-other-ai-assistants\ndocs: https://docs.zaymo.com/api-reference/authentication\n"
source_yaml_url: https://artifacts.apis.io/zaymo/authentication/zaymo-authentication.yml
summary_line: 2 schemes
tags:
- Interactive Email
- Subscription
- E-Commerce
- Marketing
- AMP Email
- Email
- Shopify
- Klaviyo
- MCP
- Upsells
---
