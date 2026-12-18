---
anonymous_access: false
api_key_in: []
api_specs:
- filename: getcore-me-activity-api-openapi.yml
  format: yaml
  label: CORE Activity API
  slug: getcore-me-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-activity-api-openapi.yml
- filename: getcore-me-add-api-openapi.yml
  format: yaml
  label: CORE Add API
  slug: getcore-me-add-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-add-api-openapi.yml
- filename: getcore-me-conversations-api-openapi.yml
  format: yaml
  label: CORE Conversations API
  slug: getcore-me-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-conversations-api-openapi.yml
- filename: getcore-me-episodes-api-openapi.yml
  format: yaml
  label: CORE Episodes API
  slug: getcore-me-episodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-episodes-api-openapi.yml
- filename: getcore-me-ingestion-queue-api-openapi.yml
  format: yaml
  label: CORE Ingestion Queue API
  slug: getcore-me-ingestion-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-ingestion-queue-api-openapi.yml
- filename: getcore-me-ingestion-rules-api-openapi.yml
  format: yaml
  label: CORE Ingestion Rules API
  slug: getcore-me-ingestion-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-ingestion-rules-api-openapi.yml
- filename: getcore-me-integration-account-api-openapi.yml
  format: yaml
  label: CORE Integration Account API
  slug: getcore-me-integration-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-integration-account-api-openapi.yml
- filename: getcore-me-integrations-api-openapi.yml
  format: yaml
  label: CORE Integrations API
  slug: getcore-me-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-integrations-api-openapi.yml
- filename: getcore-me-labels-api-openapi.yml
  format: yaml
  label: CORE Labels API
  slug: getcore-me-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-labels-api-openapi.yml
- filename: getcore-me-logs-api-openapi.yml
  format: yaml
  label: CORE Logs API
  slug: getcore-me-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-logs-api-openapi.yml
- filename: getcore-me-oauth-api-openapi.yml
  format: yaml
  label: CORE OAuth API
  slug: getcore-me-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-oauth-api-openapi.yml
- filename: getcore-me-profile-api-openapi.yml
  format: yaml
  label: CORE Profile API
  slug: getcore-me-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-profile-api-openapi.yml
- filename: getcore-me-search-api-openapi.yml
  format: yaml
  label: CORE Search API
  slug: getcore-me-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-search-api-openapi.yml
- filename: getcore-me-webhooks-api-openapi.yml
  format: yaml
  label: CORE Webhooks API
  slug: getcore-me-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: CORE Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: CORE secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: CORE
provider_slug: getcore-me
scheme_count: 2
schemes:
- bearerFormat: JWT
  description: 'Bearer token authentication supports:

    - Personal API tokens (PATs)

    - OAuth2 access tokens

    - JWT tokens


    Example: `Authorization: Bearer your_token_here`'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/getcore-me-openapi.yml
  type: http
- description: 'OAuth2 authorization code flow with PKCE support.

    Supports scopes: read, write, mcp, integration, oauth'
  flows:
  - authorizationUrl: /oauth/authorize
    flow: authorizationCode
    scopes: 5
    tokenUrl: /oauth/token
  name: oauth2
  sources:
  - openapi/getcore-me-openapi.yml
  type: oauth2
slug: getcore-me-authentication
source_filename: getcore-me-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://docs.getcore.me/mcp/authentication\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: 'Bearer token authentication supports:\n\n    - Personal API tokens (PATs)\n\n    - OAuth2 access tokens\n\n    - JWT tokens\n\n\n    Example: `Authorization: Bearer your_token_here`'\n  sources:\n  - openapi/getcore-me-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: /oauth/authorize\n    tokenUrl: /oauth/token\n    scopes: 5\n  description: 'OAuth2 authorization code flow with PKCE support.\n\n    Supports scopes: read, write, mcp, integration, oauth'\n  sources:\n  - openapi/getcore-me-openapi.yml\ndocs: https://docs.getcore.me/mcp/authentication\nderived_from: openapi/getcore-me-openapi.yml\ndocumented:\n  api_keys: 'Generate from CORE Dashboard\
  \ (https://app.getcore.me) → Settings → API\n    Keys; include in Authorization header: `Bearer your-api-key-here`. Docs: \"Simple\n    setup for development and testing\".'\n  oauth: OAuth Flow (Recommended) — follows the MCP specification (2025-06-18 basic/authorization);\n    \"Tokens auto-refresh and can be revoked\"; \"Best for production environments\".\n    Token endpoint supports authorization_code and refresh_token grants; client_secret\n    or PKCE code_verifier.\n  gateway: The self-hosted CoreBrain Gateway uses Bearer-only auth with a generated\n    gwk_... security key (docs.getcore.me/gateway/overview).\ndocs_pages:\n- https://docs.getcore.me/api-reference/oauth2-token-endpoint\n- https://docs.getcore.me/api-reference/oauth2-token-introspection\n"
source_yaml_url: https://artifacts.apis.io/getcore-me/authentication/getcore-me-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Memory
- Knowledge Graph
- Open Source
- Self-Hosted
- Personal Productivity
---
