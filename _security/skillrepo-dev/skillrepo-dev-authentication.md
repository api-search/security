---
anonymous_access: false
api_key_in: []
api_specs:
- filename: skillrepo-dev-auth-api-openapi.yml
  format: yaml
  label: SkillRepo Auth API
  slug: skillrepo-dev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillrepo-dev/openapi/skillrepo-dev-auth-api-openapi.yml
- filename: skillrepo-dev-catalog-api-openapi.yml
  format: yaml
  label: SkillRepo Catalog API
  slug: skillrepo-dev-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillrepo-dev/openapi/skillrepo-dev-catalog-api-openapi.yml
- filename: skillrepo-dev-content-api-openapi.yml
  format: yaml
  label: SkillRepo Content API
  slug: skillrepo-dev-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillrepo-dev/openapi/skillrepo-dev-content-api-openapi.yml
- filename: skillrepo-dev-library-api-openapi.yml
  format: yaml
  label: SkillRepo Library API
  slug: skillrepo-dev-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillrepo-dev/openapi/skillrepo-dev-library-api-openapi.yml
- filename: skillrepo-dev-skills-api-openapi.yml
  format: yaml
  label: SkillRepo Skills API
  slug: skillrepo-dev-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillrepo-dev/openapi/skillrepo-dev-skills-api-openapi.yml
- filename: skillrepo-dev-system-api-openapi.yml
  format: yaml
  label: SkillRepo System API
  slug: skillrepo-dev-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillrepo-dev/openapi/skillrepo-dev-system-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: SkillRepo Authentication
name_suffix: Authentication
oauth_flows: []
overview: SkillRepo secures its APIs with http and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: SkillRepo
provider_slug: skillrepo-dev
scheme_count: 3
schemes:
- bearerFormat: sk_live_* opaque token
  description: 'Personal access key. Created at /app/connect. Scopes: `registry:read` (default) and `registry:write` (opt-in at creation). Transmitted as `Authorization: Bearer sk_live_...`.'
  name: bearerAccessKey
  note: sk_live_ access keys "never expire"; carry registry:read or registry:write; writes (POST, DELETE) require registry:write, else 403 insufficient_scope.
  scheme: bearer
  sources:
  - openapi/skillrepo-dev-openapi.yml
  type: http
- bearerFormat: ck_live_* opaque token
  description: Catalog key for the catalog discovery routes (/catalog/skills and subpaths). "Keys are provisioned by the SkillRepo team — email hello@skillrepo.dev to request access."
  name: bearerCatalogKey
  scheme: bearer
  sources:
  - openapi/_original/skillrepo-dev-openapi.json
  - https://skillrepo.dev/docs/api
  type: http
- applies_to: MCP endpoint only (not declared in the OpenAPI)
  description: OAuth 2.1 for third-party agents on the MCP endpoint (ot_… access tokens, rt_… refresh tokens). Dynamic client registration (RFC 7591), authorization code + PKCE S256, public clients (token_endpoint_auth_method none), resource https://mcp.skillrepo.dev. "OAuth tokens are issued with the registry:read scope only. Access tokens expire after 1 hour and rotate via refresh tokens (30-day TTL)."
  discovery:
  - https://skillrepo.dev/.well-known/oauth-authorization-server
  - https://skillrepo.dev/.well-known/oauth-protected-resource
  flows:
    authorizationCode:
      authorizationUrl: https://skillrepo.dev/api/oauth/authorize
      refreshUrl: https://skillrepo.dev/api/oauth/token
      scopes:
        registry:read: Read skills and library
      tokenUrl: https://skillrepo.dev/api/oauth/token
  name: mcpOAuth21
  sources:
  - https://skillrepo.dev/docs/mcp-reference
  - https://skillrepo.dev/.well-known/oauth-authorization-server
  type: oauth2
slug: skillrepo-dev-authentication
source_filename: skillrepo-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: searched\nsource:\n- https://skillrepo.dev/docs/mcp-reference\n- https://skillrepo.dev/docs/automation\n- https://skillrepo.dev/docs/api\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAccessKey\n  type: http\n  scheme: bearer\n  bearerFormat: sk_live_* opaque token\n  description: 'Personal access key. Created at /app/connect. Scopes: `registry:read` (default) and `registry:write` (opt-in at creation). Transmitted as `Authorization: Bearer sk_live_...`.'\n  sources:\n  - openapi/skillrepo-dev-openapi.yml\n  note: sk_live_ access keys \"never expire\"; carry registry:read or registry:write; writes (POST, DELETE) require registry:write, else 403 insufficient_scope.\n- name: bearerCatalogKey\n  type: http\n  scheme: bearer\n  bearerFormat: ck_live_* opaque token\n  description: Catalog key for the catalog discovery routes (/catalog/skills and subpaths). \"Keys are provisioned by the SkillRepo team — email hello@skillrepo.dev\
  \ to request access.\"\n  sources:\n  - openapi/_original/skillrepo-dev-openapi.json\n  - https://skillrepo.dev/docs/api\n- name: mcpOAuth21\n  type: oauth2\n  description: OAuth 2.1 for third-party agents on the MCP endpoint (ot_… access tokens, rt_… refresh tokens). Dynamic client registration (RFC 7591), authorization code + PKCE S256, public clients (token_endpoint_auth_method\n    none), resource https://mcp.skillrepo.dev. \"OAuth tokens are issued with the registry:read scope only. Access tokens expire after 1 hour and rotate via refresh tokens (30-day TTL).\"\n  flows:\n    authorizationCode:\n      authorizationUrl: https://skillrepo.dev/api/oauth/authorize\n      tokenUrl: https://skillrepo.dev/api/oauth/token\n      refreshUrl: https://skillrepo.dev/api/oauth/token\n      scopes:\n        registry:read: Read skills and library\n  discovery:\n  - https://skillrepo.dev/.well-known/oauth-authorization-server\n  - https://skillrepo.dev/.well-known/oauth-protected-resource\n  applies_to:\
  \ MCP endpoint only (not declared in the OpenAPI)\n  sources:\n  - https://skillrepo.dev/docs/mcp-reference\n  - https://skillrepo.dev/.well-known/oauth-authorization-server\ndocs: https://skillrepo.dev/docs/mcp-reference\n"
source_yaml_url: https://artifacts.apis.io/skillrepo-dev/authentication/skillrepo-dev-authentication.yml
summary_line: http/oauth2 · 3 schemes
tags:
- Company
- AI Agents
- Agent Skills
- MCP
- Developer Tools
- Governance
- Registry
---
