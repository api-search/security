---
anonymous_access: false
api_key_in: []
api_specs:
- filename: momentic-analytics-api-openapi.yml
  format: yaml
  label: Momentic Analytics API
  slug: momentic-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/momentic/openapi/momentic-analytics-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Momentic Authentication
name_suffix: Authentication
oauth_flows: []
overview: Momentic declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Momentic
provider_slug: momentic
scheme_count: 3
schemes:
- description: 'Organization API key, sent as `Authorization: Bearer <key>` on every request. Created and revoked at https://app.momentic.ai/settings/api-keys. Shown once on creation. Scoped to the organization that owns the key.'
  name: bearerAuth
  scheme: bearer
  source: https://api.momentic.ai/openapi.json
  type: http
- description: Direct OAuth 2.1 with PKCE against https://auth.momentic.ai. Used by remote MCP clients that cannot run shell commands (ChatGPT, Claude.ai). Dynamic client registration via the authorization server's registration_endpoint. An API key does not authenticate a direct MCP connection.
  flows:
    authorizationCode:
      authorization_server: https://auth.momentic.ai
      metadata_url: https://auth.momentic.ai/.well-known/oauth-authorization-server
      pkce: required
      protected_resource_metadata: https://mcp.momentic.ai/.well-known/oauth-protected-resource
      registration: dynamic
  name: hosted-mcp-oauth
  source: https://momentic.ai/auth.md
  type: oauth2
- description: 'Agent identity flow documented at https://api.momentic.ai/auth.md. Two

    registration types: `anonymous` (pre-claim API access, no human signup)

    and `service_auth` (human claim ceremony for an existing account or

    broader access). Yields an identity assertion that is exchanged for

    access and refresh tokens. The guide explicitly states that an identity

    assertion, refresh token, and exchanged access token are not

    organization API keys.

    '
  name: agent-registration
  source: https://api.momentic.ai/auth.md
  type: oauth2
slug: momentic-authentication
source_filename: momentic-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://momentic.ai/auth.md\ndocs: https://momentic.ai/auth.md\nname: Momentic authentication\nsummary: |\n  Momentic publishes two first-party credential paths. The public Analytics REST\n  API at https://api.momentic.ai uses an organization API key sent as a\n  `Authorization: Bearer <key>` header. The hosted MCP endpoint at\n  https://mcp.momentic.ai uses OAuth 2.1 with PKCE against the authorization\n  server at https://auth.momentic.ai. Agent identities use a separate\n  registration flow at https://api.momentic.ai/auth.md (anonymous or\n  service_auth) that yields assertions and access tokens; these are explicitly\n  not organization API keys.\nschemes:\n  - type: http\n    scheme: bearer\n    name: bearerAuth\n    description: 'Organization API key, sent as `Authorization: Bearer <key>` on every request. Created and revoked at https://app.momentic.ai/settings/api-keys. Shown once on creation. Scoped to the organization\
  \ that owns the key.'\n    source: https://api.momentic.ai/openapi.json\n  - type: oauth2\n    name: hosted-mcp-oauth\n    description: 'Direct OAuth 2.1 with PKCE against https://auth.momentic.ai. Used by remote MCP clients that cannot run shell commands (ChatGPT, Claude.ai). Dynamic client registration via the authorization server''s registration_endpoint. An API key does not authenticate a direct MCP connection.'\n    source: https://momentic.ai/auth.md\n    flows:\n      authorizationCode:\n        authorization_server: https://auth.momentic.ai\n        metadata_url: https://auth.momentic.ai/.well-known/oauth-authorization-server\n        protected_resource_metadata: https://mcp.momentic.ai/.well-known/oauth-protected-resource\n        pkce: required\n        registration: dynamic\n  - type: oauth2\n    name: agent-registration\n    description: |\n      Agent identity flow documented at https://api.momentic.ai/auth.md. Two\n      registration types: `anonymous` (pre-claim API access,\
  \ no human signup)\n      and `service_auth` (human claim ceremony for an existing account or\n      broader access). Yields an identity assertion that is exchanged for\n      access and refresh tokens. The guide explicitly states that an identity\n      assertion, refresh token, and exchanged access token are not\n      organization API keys.\n    source: https://api.momentic.ai/auth.md\ndiscovery:\n  openapi: https://momentic.ai/docs/api-reference/openapi.json\n  openapi_mirror: https://api.momentic.ai/openapi.json\n  api_catalog: https://momentic.ai/.well-known/api-catalog\n  mcp_protected_resource: https://mcp.momentic.ai/.well-known/oauth-protected-resource\n  api_protected_resource: https://api.momentic.ai/.well-known/oauth-protected-resource\n  authorization_server_metadata: https://auth.momentic.ai/.well-known/oauth-authorization-server\n  agent_registration_guide: https://api.momentic.ai/auth.md\nrotation: |\n  Delete the key at https://app.momentic.ai/settings/api-keys. Deletion\
  \ is\n  immediate; later requests with that key return 403. To rotate: create the\n  new key, move agents, delete the old key. An agent cannot revoke a key\n  through the API.\n"
source_yaml_url: https://artifacts.apis.io/momentic/authentication/momentic-authentication.yml
summary_line: 3 schemes
tags:
- Artificial Intelligence
- Testing
- Automation
- QA
- Mobile Testing
- CI/CD
- Developers
- Platform
---
