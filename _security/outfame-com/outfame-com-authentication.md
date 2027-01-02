---
anonymous_access: false
api_key_in: []
api_specs:
- filename: outfame-com-agents-api-openapi.yml
  format: yaml
  label: Outfame Agents API
  slug: outfame-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outfame-com/openapi/outfame-com-agents-api-openapi.yml
auth_types: []
description: Authentication methods for Outfame API
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Outfame Authentication
name_suffix: Authentication
oauth_flows: []
overview: Outfame declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Outfame
provider_slug: outfame-com
scheme_count: 3
schemes:
- evidence: API keys are the simplest way to authenticate. Include your key in the `Authorization` header of every request using the `Bearer` scheme.
  header: Authorization
  how_to_obtain: Create and manage keys in the dashboard under Settings → API Keys.
  location: header
  name: API Key
  type: http-bearer
- authorize_url: https://auth.outfame.com/oauth/authorize
  evidence: Use OAuth 2.0 when your app needs to act on behalf of an Outfame user — typical for SaaS platforms, agencies, and multi-tenant setups.
  flows:
  - authorization_code
  how_to_obtain: Register an OAuth application in the dashboard, then follow the Authorization Code Flow.
  name: OAuth 2.0
  scopes:
  - accounts:read
  - accounts:write
  - analytics:read
  type: oauth2
- evidence: Only `anonymous` registration with credential type `api_key` is offered.
  header: Authorization
  how_to_obtain: 'POST to https://www.outfame.com/api/agent-auth/register with { "type": "anonymous", "requested_credential_type": "api_key", ... } to receive a credential.'
  location: header
  name: Anonymous API Key for agents
  scopes:
  - public:read
  - account:read
  type: other
slug: outfame-com-authentication
source_filename: outfame-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.outfame.com/docs/authentication.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.outfame.com/docs/authentication.md\nsources:\n- https://www.outfame.com/docs/authentication.md\n- https://www.outfame.com/docs/quick-start\n- https://www.outfame.com/docs/authentication\n- https://www.outfame.com/auth.md\n- https://www.outfame.com/docs/agents/account-access\ndescription: Authentication methods for Outfame API\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: API keys are the simplest way to authenticate. Include your key in the `Authorization` header of every request using the `Bearer`\n    scheme.\n  location: header\n  header: Authorization\n  how_to_obtain: Create and manage keys in the dashboard under Settings → API Keys.\n- type: oauth2\n  name: OAuth 2.0\n  evidence: Use OAuth 2.0 when your app needs to act on behalf of an Outfame user — typical for SaaS platforms, agencies, and multi-tenant setups.\n  flows:\n  - authorization_code\n\
  \  authorize_url: https://auth.outfame.com/oauth/authorize\n  scopes:\n  - accounts:read\n  - accounts:write\n  - analytics:read\n  how_to_obtain: Register an OAuth application in the dashboard, then follow the Authorization Code Flow.\n- type: other\n  name: Anonymous API Key for agents\n  evidence: Only `anonymous` registration with credential type `api_key` is offered.\n  location: header\n  header: Authorization\n  scopes:\n  - public:read\n  - account:read\n  how_to_obtain: 'POST to https://www.outfame.com/api/agent-auth/register with { \"type\": \"anonymous\", \"requested_credential_type\": \"api_key\",\n    ... } to receive a credential.'\ndocs: https://www.outfame.com/docs/authentication.md\nsurface_note: 'The API Key and OAuth 2.0 (auth.outfame.com) schemes are documented for the customer REST API at api.outfame.com/v1, which with\n  auth.outfame.com did not resolve in DNS on 2026-12-23. The live surface is the agent API at https://www.outfame.com/api/agents/v1: public endpoints\n\
  \  need no auth, and /me takes OAuth 2.1 (issuer https://www.outfame.com, authorization code + PKCE S256, scope account:read, metadata at /.well-known/oauth-authorization-server)\n  or a claimed auth.md credential (ofak_...), per openapi/outfame-com-openapi.yml and https://www.outfame.com/docs/agents/account-access.'\n"
source_yaml_url: https://artifacts.apis.io/outfame-com/authentication/outfame-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Instagram
- TikTok
- Social Media Marketing
- Growth Marketing
- Influencer Marketing
- MCP
- A2A
- AI Agents
---
