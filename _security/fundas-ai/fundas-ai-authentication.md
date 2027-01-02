---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fundas-ai-account-api-openapi.yml
  format: yaml
  label: Fundas Account API
  slug: fundas-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-account-api-openapi.yml
- filename: fundas-ai-alerts-api-openapi.yml
  format: yaml
  label: Fundas Alerts API
  slug: fundas-ai-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-alerts-api-openapi.yml
- filename: fundas-ai-answers-api-openapi.yml
  format: yaml
  label: Fundas Answers API
  slug: fundas-ai-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-answers-api-openapi.yml
- filename: fundas-ai-any-metric-api-openapi.yml
  format: yaml
  label: Fundas Any metric API
  slug: fundas-ai-any-metric-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-any-metric-api-openapi.yml
- filename: fundas-ai-delta-loads-api-openapi.yml
  format: yaml
  label: Fundas Delta loads API
  slug: fundas-ai-delta-loads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-delta-loads-api-openapi.yml
- filename: fundas-ai-freight-supply-chains-api-openapi.yml
  format: yaml
  label: Fundas Freight & supply chains API
  slug: fundas-ai-freight-supply-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-freight-supply-chains-api-openapi.yml
- filename: fundas-ai-housing-construction-api-openapi.yml
  format: yaml
  label: Fundas Housing & construction API
  slug: fundas-ai-housing-construction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-housing-construction-api-openapi.yml
- filename: fundas-ai-mcp-api-openapi.yml
  format: yaml
  label: Fundas MCP API
  slug: fundas-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-mcp-api-openapi.yml
- filename: fundas-ai-metadata-api-openapi.yml
  format: yaml
  label: Fundas Metadata API
  slug: fundas-ai-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-metadata-api-openapi.yml
- filename: fundas-ai-public-companies-api-openapi.yml
  format: yaml
  label: Fundas Public companies API
  slug: fundas-ai-public-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-public-companies-api-openapi.yml
- filename: fundas-ai-query-api-openapi.yml
  format: yaml
  label: Fundas Query API
  slug: fundas-ai-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-query-api-openapi.yml
- filename: fundas-ai-restaurants-food-api-openapi.yml
  format: yaml
  label: Fundas Restaurants & food API
  slug: fundas-ai-restaurants-food-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-restaurants-food-api-openapi.yml
- filename: fundas-ai-retail-e-commerce-api-openapi.yml
  format: yaml
  label: Fundas Retail & e-commerce API
  slug: fundas-ai-retail-e-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-retail-e-commerce-api-openapi.yml
- filename: fundas-ai-small-business-loans-api-openapi.yml
  format: yaml
  label: Fundas Small business loans API
  slug: fundas-ai-small-business-loans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-small-business-loans-api-openapi.yml
- filename: fundas-ai-travel-tourism-api-openapi.yml
  format: yaml
  label: Fundas Travel & tourism API
  slug: fundas-ai-travel-tourism-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-travel-tourism-api-openapi.yml
- filename: fundas-ai-world-economy-api-openapi.yml
  format: yaml
  label: Fundas World economy API
  slug: fundas-ai-world-economy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-world-economy-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Fundas Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fundas declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Fundas
provider_slug: fundas-ai
scheme_count: 3
schemes:
- applies_to: Skyread REST API and MCP
  evidence: 'curl -H "Authorization: Bearer YOUR_SKYREAD_KEY" https://skyread.fundas.ai/api/v1/briefings/restaurants'
  header: Authorization
  in: header
  name: skyread_api_key
  note: API keys are a Team & AI Agent Pro feature; keys are created and revoked in the account.
  scheme: bearer
  type: http
- applies_to: Skyread MCP server
  dynamic_client_registration: https://skyread.fundas.ai/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://skyread.fundas.ai/oauth/authorize
      scopes:
        horizoniq: Skyread access (scope named in the protected-resource metadata)
      tokenUrl: https://skyread.fundas.ai/oauth/token
  metadata: https://skyread.fundas.ai/.well-known/oauth-authorization-server
  name: skyread_oauth
  pkce: S256
  type: oauth2
- applies_to: Deepread MCP server
  flows:
    authorizationCode:
      authorizationUrl: https://riseiq-bigcommerce-production.up.railway.app/oauth/authorize
      scopes:
        deepread:campaigns: ''
        deepread:flows: ''
        deepread:read: ''
        deepread:storefront: ''
        deepread:tasks: ''
      tokenUrl: https://riseiq-bigcommerce-production.up.railway.app/oauth/token
  metadata: https://riseiq-bigcommerce-production.up.railway.app/.well-known/oauth-authorization-server
  name: deepread_oauth
  type: oauth2
slug: fundas-ai-authentication
source_filename: fundas-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://skyread.fundas.ai/connect\ndocs: https://skyread.fundas.ai/connect\nschemes:\n- name: skyread_api_key\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  applies_to: Skyread REST API and MCP\n  evidence: 'curl -H \"Authorization: Bearer YOUR_SKYREAD_KEY\" https://skyread.fundas.ai/api/v1/briefings/restaurants'\n  note: API keys are a Team & AI Agent Pro feature; keys are created and revoked in the account.\n- name: skyread_oauth\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://skyread.fundas.ai/oauth/authorize\n      tokenUrl: https://skyread.fundas.ai/oauth/token\n      scopes:\n        horizoniq: Skyread access (scope named in the protected-resource metadata)\n  pkce: S256\n  dynamic_client_registration: https://skyread.fundas.ai/oauth/register\n  metadata: https://skyread.fundas.ai/.well-known/oauth-authorization-server\n  applies_to: Skyread MCP server\n- name:\
  \ deepread_oauth\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://riseiq-bigcommerce-production.up.railway.app/oauth/authorize\n      tokenUrl: https://riseiq-bigcommerce-production.up.railway.app/oauth/token\n      scopes:\n        deepread:read: ''\n        deepread:campaigns: ''\n        deepread:flows: ''\n        deepread:storefront: ''\n        deepread:tasks: ''\n  metadata: https://riseiq-bigcommerce-production.up.railway.app/.well-known/oauth-authorization-server\n  applies_to: Deepread MCP server\nsummary: Skyread REST takes a Bearer API key; both MCP servers use OAuth 2.1 authorization code with discovery via RFC 9728 protected-resource and RFC 8414 authorization-server metadata. The published OpenAPI declares no securitySchemes.\n"
source_yaml_url: https://artifacts.apis.io/fundas-ai/authentication/fundas-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Customer Intelligence
- E-Commerce
- Economic Data
- Public Data
- MCP
- Shopify
- BigCommerce
- Site Selection
- AI Agents
---
