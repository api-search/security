---
anonymous_access: false
api_key_in:
- cookie
- header
api_specs:
- filename: arpio-accounts-api-openapi.yml
  format: yaml
  label: Arpio Accounts API
  slug: arpio-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpio/openapi/arpio-accounts-api-openapi.yml
- filename: arpio-auth-api-openapi.yml
  format: yaml
  label: Arpio Auth API
  slug: arpio-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpio/openapi/arpio-auth-api-openapi.yml
- filename: arpio-awsmarketplace-api-openapi.yml
  format: yaml
  label: Arpio Aws Marketplace API
  slug: arpio-awsmarketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpio/openapi/arpio-awsmarketplace-api-openapi.yml
- filename: arpio-azure-api-openapi.yml
  format: yaml
  label: Arpio Azure API
  slug: arpio-azure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpio/openapi/arpio-azure-api-openapi.yml
- filename: arpio-azuremarketplace-api-openapi.yml
  format: yaml
  label: Arpio Azure Marketplace API
  slug: arpio-azuremarketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpio/openapi/arpio-azuremarketplace-api-openapi.yml
- filename: arpio-entitlements-api-openapi.yml
  format: yaml
  label: Arpio Entitlements API
  slug: arpio-entitlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpio/openapi/arpio-entitlements-api-openapi.yml
- filename: arpio-health-api-openapi.yml
  format: yaml
  label: Arpio Health API
  slug: arpio-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpio/openapi/arpio-health-api-openapi.yml
- filename: arpio-identity-providers-api-openapi.yml
  format: yaml
  label: Arpio Identity Providers API
  slug: arpio-identity-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpio/openapi/arpio-identity-providers-api-openapi.yml
- filename: arpio-info-api-openapi.yml
  format: yaml
  label: Arpio Info API
  slug: arpio-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpio/openapi/arpio-info-api-openapi.yml
- filename: arpio-oauth-api-openapi.yml
  format: yaml
  label: Arpio OAuth API
  slug: arpio-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpio/openapi/arpio-oauth-api-openapi.yml
- filename: arpio-openapi-json-api-openapi.yml
  format: yaml
  label: Arpio Openapi.json API
  slug: arpio-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpio/openapi/arpio-openapi-json-api-openapi.yml
- filename: arpio-openapi-yml-api-openapi.yml
  format: yaml
  label: Arpio Openapi.yml API
  slug: arpio-openapi-yml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpio/openapi/arpio-openapi-yml-api-openapi.yml
- filename: arpio-users-api-openapi.yml
  format: yaml
  label: Arpio Users API
  slug: arpio-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpio/openapi/arpio-users-api-openapi.yml
- filename: arpio-well-known-api-openapi.yml
  format: yaml
  label: Arpio .well Known API
  slug: arpio-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpio/openapi/arpio-well-known-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Arpio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Arpio secures its APIs with apiKey and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Arpio
provider_slug: arpio
scheme_count: 3
schemes:
- description: Cookie-based session authentication
  in: cookie
  name: SessionCookieAuth
  parameter: ArpioSession
  sources:
  - openapi/arpio-openapi.yml
  type: apiKey
- description: API key authentication
  docs_note: 'Docs: ''Authentication : Required (use X-Api-Key: <apiKeyId>:<secret> )''. An account administrator generates keys in the console under Settings > Account Settings > API Keys, or with the create-api-key script in github.com/arpio/arpio-scripts; the script prints an apiKeyID and secret, exported as ARPIO_API_KEY=<apiKeyID>:<secret>.'
  format: <apiKeyId>:<secret>
  in: header
  name: ApiKeyAuth
  parameter: X-Api-Key
  sources:
  - openapi/arpio-openapi.yml
  type: apiKey
- applies_to: https://api.arpio.io/mcp
  authorization_endpoint: https://app.arpio.io/oauth/authorize
  flows:
  - authorization_code
  - refresh_token
  name: MCP OAuth 2.0
  pkce:
  - S256
  registration_endpoint: https://api.arpio.io/api/oauth/register
  sources:
  - https://api.arpio.io/.well-known/oauth-authorization-server
  - https://api.arpio.io/.well-known/oauth-protected-resource/mcp
  token_endpoint: https://api.arpio.io/api/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: arpio-authentication
source_filename: arpio-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://docs.arpio.io/arpio-api-guide\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - cookie\n  - header\nschemes:\n- name: SessionCookieAuth\n  type: apiKey\n  in: cookie\n  parameter: ArpioSession\n  description: Cookie-based session authentication\n  sources:\n  - openapi/arpio-openapi.yml\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: API key authentication\n  sources:\n  - openapi/arpio-openapi.yml\n  format: <apiKeyId>:<secret>\n  docs_note: 'Docs: ''Authentication : Required (use X-Api-Key: <apiKeyId>:<secret> )''. An account administrator generates keys in the console under Settings > Account Settings > API Keys, or with the create-api-key script in github.com/arpio/arpio-scripts; the script prints an apiKeyID and secret, exported as ARPIO_API_KEY=<apiKeyID>:<secret>.'\n- name: MCP OAuth 2.0\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n\
  \  pkce:\n  - S256\n  authorization_endpoint: https://app.arpio.io/oauth/authorize\n  token_endpoint: https://api.arpio.io/api/oauth/token\n  registration_endpoint: https://api.arpio.io/api/oauth/register\n  token_endpoint_auth_methods:\n  - none\n  applies_to: https://api.arpio.io/mcp\n  sources:\n  - https://api.arpio.io/.well-known/oauth-authorization-server\n  - https://api.arpio.io/.well-known/oauth-protected-resource/mcp\ndocs: https://docs.arpio.io/arpio-api-guide\nderived_from: openapi/arpio-openapi.yml\nsso:\n  protocols:\n  - SAML 2.0\n  docs: https://docs.arpio.io/single-sign-on-sso\n  note: Console sign-in supports SAML 2.0 identity providers (Okta, Google Workspace and others documented); this governs console users, not API keys.\n"
source_yaml_url: https://artifacts.apis.io/arpio/authentication/arpio-authentication.yml
summary_line: apiKey/oauth2 · 3 schemes
tags:
- Disaster Recovery
- Cloud
- Amazon Web Services
- Microsoft Azure
- Ransomware Protection
- Hybrid Cloud
- Multi-Region Redundancy
- AI Agents
- Backup
- Business Continuity
---
