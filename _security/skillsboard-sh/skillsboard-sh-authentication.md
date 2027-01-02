---
anonymous_access: false
api_key_in: []
api_specs:
- filename: skillsboard-sh-check-api-openapi.yml
  format: yaml
  label: Skills Board Check API
  slug: skillsboard-sh-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsboard-sh/openapi/skillsboard-sh-check-api-openapi.yml
- filename: skillsboard-sh-health-api-openapi.yml
  format: yaml
  label: Skills Board Health API
  slug: skillsboard-sh-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsboard-sh/openapi/skillsboard-sh-health-api-openapi.yml
- filename: skillsboard-sh-mcp-api-openapi.yml
  format: yaml
  label: Skills Board MCP API
  slug: skillsboard-sh-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsboard-sh/openapi/skillsboard-sh-mcp-api-openapi.yml
- filename: skillsboard-sh-server-json-api-openapi.yml
  format: yaml
  label: Skills Board Server.json API
  slug: skillsboard-sh-server-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsboard-sh/openapi/skillsboard-sh-server-json-api-openapi.yml
- filename: skillsboard-sh-well-known-api-openapi.yml
  format: yaml
  label: Skills Board .well Known API
  slug: skillsboard-sh-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsboard-sh/openapi/skillsboard-sh-well-known-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Skills Board Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Skills Board secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Skills Board
provider_slug: skillsboard-sh
scheme_count: 1
schemes:
- description: User-delegated access. Register with RFC 7591 dynamic client registration, then run authorization code + PKCE. See https://www.skillsboard.sh/auth.md.
  flows:
  - authorizationUrl: https://www.skillsboard.sh/api/auth/oauth2/authorize
    flow: authorizationCode
    registrationUrl: https://www.skillsboard.sh/api/auth/oauth2/register
    scopes: 6
    tokenUrl: https://www.skillsboard.sh/api/auth/oauth2/token
  name: oauth2
  sources:
  - openapi/skillsboard-sh-openapi.yml
  - https://www.skillsboard.sh/auth.md
  type: oauth2
slug: skillsboard-sh-authentication
source_filename: skillsboard-sh-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: searched\nsource: https://www.skillsboard.sh/auth.md\ndocs: https://www.skillsboard.sh/auth.md\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\n  pkce: required\n  dynamic_client_registration: RFC 7591 (open, no credential needed)\n  token_placement: Authorization Bearer header only (not query string or form body)\n  audience: https://www.skillsboard.sh/api/mcp\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://www.skillsboard.sh/api/auth/oauth2/authorize\n    tokenUrl: https://www.skillsboard.sh/api/auth/oauth2/token\n    registrationUrl: https://www.skillsboard.sh/api/auth/oauth2/register\n    scopes: 6\n  description: User-delegated access. Register with RFC 7591 dynamic client registration, then run authorization code + PKCE. See https://www.skillsboard.sh/auth.md.\n  sources:\n  - openapi/skillsboard-sh-openapi.yml\n  - https://www.skillsboard.sh/auth.md\n\
  discovery:\n  protected_resource_metadata: https://www.skillsboard.sh/.well-known/oauth-protected-resource\n  authorization_server_metadata: https://www.skillsboard.sh/.well-known/oauth-authorization-server\n  authorization_server: https://www.skillsboard.sh/api/auth\nnotes:\n- '\"Skills Board issues user-delegated tokens only.\" No client credentials grant, no anonymous agent identity, no ID-JAG exchange (auth.md).'\n- Tokens are audience-bound (RFC 8707 resource) to the MCP endpoint; a token minted for another resource is refused (developers page).\n- Unauthenticated MCP calls answer 401 with a WWW-Authenticate header naming the protected resource metadata. Without skills:read the MCP endpoint answers 403.\n- Revocation via the revocation_endpoint in the authorization server metadata; after revoke the MCP endpoint answers 401 and the client should rerun the authorization code flow, not re-register. No revocation push notifications.\n- Read from the docs only; no auth, token or registration\
  \ endpoint was called.\n"
source_yaml_url: https://artifacts.apis.io/skillsboard-sh/authentication/skillsboard-sh-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- AI Agents
- Agent Skills
- MCP
- Skills Registry
- Open Source
- Developer Tools
---
