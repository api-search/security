---
anonymous_access: false
api_key_in: []
api_specs:
- filename: corveil-io-clients-openapi-generated.yml
  format: yaml
  label: Corveil AI Gateway
  slug: corveil-ai-gateway
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corveil-io/openapi/_ae-authored/corveil-io-clients-openapi-generated.yml
- filename: corveil-io-core-openapi-generated.yml
  format: yaml
  label: Corveil Webhooks
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corveil-io/openapi/_ae-authored/corveil-io-core-openapi-generated.yml
- filename: corveil-io-sensors-openapi-generated.yml
  format: yaml
  label: Corveil Sensors API
  slug: sensors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corveil-io/openapi/_ae-authored/corveil-io-sensors-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 6
method: searched
name: Corveil Authentication
name_suffix: Authentication
oauth_flows: []
overview: Corveil declares 6 security scheme(s) across its OpenAPI definitions.
provider_name: Corveil
provider_slug: corveil-io
scheme_count: 6
schemes:
- applies_to:
  - https://corveil.io/mcp
  header: X-Corveil-Key
  in: header
  key_prefix: sk-citadel-
  name: virtualApiKeyHeader
  note: x-api-key is also accepted. /mcp requires a Full access key; a Gateway key is refused with 401.
  type: apiKey
- applies_to:
  - https://corveil.io/v1
  key_prefix: sk-citadel-
  name: virtualApiKeyBearer
  scheme: bearer
  source: https://corveil.com/docs/clients/curl-rest
  type: http
- dynamic_client_registration: https://corveil.io/mcp/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://corveil.io/mcp/oauth/authorize
      pkce: S256
      refreshUrl: https://corveil.io/mcp/oauth/token
      tokenUrl: https://corveil.io/mcp/oauth/token
  lifetimes: Access tokens last 1 hour. Refresh tokens last 30 days and rotate on every use.
  metadata: https://corveil.io/.well-known/oauth-authorization-server
  name: oauth2
  token_prefix: crv_at_
  type: oauth2
- applies_to:
  - https://corveil.io/mcp
  key_prefix: crv_agent_
  name: agentKey
  note: Issued by an admin under People & Access, Agent Keys; reaches only the ontology_* tools.
  scheme: bearer
  source: https://corveil.com/docs/agent-keys
  type: http
- name: oidcAccessToken
  note: OIDC access tokens from your identity provider accepted directly on the inference API (Trust Center).
  source: https://corveil.com/trust
  type: openIdConnect
- name: sso
  note: Enterprise single sign-on through WorkOS (Okta, Microsoft Entra ID, Google, other SAML or OIDC IdPs) and SCIM Directory Sync for the dashboard.
  source: https://corveil.com/docs/concepts/sso
  type: sso
slug: corveil-io-authentication
source_filename: corveil-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://corveil.com/docs/mcp\ndocs: https://corveil.com/docs/mcp\nsummary: Corveil authenticates with virtual API keys (sk-citadel-...), agent keys (crv_agent_...) for agents acting as themselves, OAuth 2.0 authorization code with PKCE and dynamic client registration for interactive MCP clients (bearer crv_at_...), and enterprise SSO through WorkOS. Gateway keys work only for model requests under /v1; Full access keys also work on /mcp and the Corveil API.\nschemes:\n- name: virtualApiKeyHeader\n  type: apiKey\n  in: header\n  header: X-Corveil-Key\n  key_prefix: sk-citadel-\n  applies_to: [https://corveil.io/mcp]\n  note: x-api-key is also accepted. /mcp requires a Full access key; a Gateway key is refused with 401.\n- name: virtualApiKeyBearer\n  type: http\n  scheme: bearer\n  key_prefix: sk-citadel-\n  applies_to: [https://corveil.io/v1]\n  source: https://corveil.com/docs/clients/curl-rest\n- name: oauth2\n  type: oauth2\n\
  \  flows:\n    authorizationCode:\n      authorizationUrl: https://corveil.io/mcp/oauth/authorize\n      tokenUrl: https://corveil.io/mcp/oauth/token\n      refreshUrl: https://corveil.io/mcp/oauth/token\n      pkce: S256\n  dynamic_client_registration: https://corveil.io/mcp/oauth/register\n  token_prefix: crv_at_\n  lifetimes: Access tokens last 1 hour. Refresh tokens last 30 days and rotate on every use.\n  metadata: https://corveil.io/.well-known/oauth-authorization-server\n- name: agentKey\n  type: http\n  scheme: bearer\n  key_prefix: crv_agent_\n  applies_to: [https://corveil.io/mcp]\n  note: Issued by an admin under People & Access, Agent Keys; reaches only the ontology_* tools.\n  source: https://corveil.com/docs/agent-keys\n- name: oidcAccessToken\n  type: openIdConnect\n  note: OIDC access tokens from your identity provider accepted directly on the inference API (Trust Center).\n  source: https://corveil.com/trust\n- name: sso\n  type: sso\n  note: Enterprise single sign-on\
  \ through WorkOS (Okta, Microsoft Entra ID, Google, other SAML or OIDC IdPs) and SCIM Directory Sync for the dashboard.\n  source: https://corveil.com/docs/concepts/sso\n"
source_yaml_url: https://artifacts.apis.io/corveil-io/authentication/corveil-io-authentication.yml
summary_line: 6 schemes
tags:
- Company
- AI Gateway
- Knowledge Graph
- MCP
- AI Governance
- LLM
- Agents
- Developer Tools
---
