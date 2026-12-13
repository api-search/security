---
anonymous_access: false
api_key_in: []
api_specs:
- filename: submitmap-com-mcp-api-openapi.yml
  format: yaml
  label: SubmitMap MCP API
  slug: submitmap-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/submitmap-com/openapi/submitmap-com-mcp-api-openapi.yml
auth_types:
- oauth2
- http-bearer
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SubmitMap Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: SubmitMap secures its APIs with oauth2 and http-bearer across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: SubmitMap
provider_slug: submitmap-com
scheme_count: 2
schemes:
- description: Dynamic client registration and PKCE (ADR 0021). See https://submitmap.com/auth.md.
  discovery:
  - https://submitmap.com/.well-known/oauth-protected-resource (RFC 9728)
  - https://submitmap.com/.well-known/oauth-authorization-server (RFC 8414)
  dynamic_client_registration: POST https://submitmap.com/api/oauth/register (RFC 7591); open and anonymous, public clients, no client secret.
  flows:
  - authorizationUrl: https://submitmap.com/api/oauth/authorize
    flow: authorizationCode
    pkce: S256 required
    scopes: 1
    tokenUrl: https://submitmap.com/api/oauth/token
  name: oauth2
  refresh_tokens: true
  sources:
  - openapi/submitmap-com-openapi.yml
  - https://submitmap.com/auth.md
  type: oauth2
- description: 'A maker mints a token at https://submitmap.com/app/tokens/. "It is a bearer token of the same standing as an OAuth access token: Authorization: Bearer smap_...". Shown once; only a hash is stored.'
  format: smap_...
  name: personal-token
  scheme: bearer
  sources:
  - https://submitmap.com/auth.md
  - https://submitmap.com/docs/setup/
  type: http
slug: submitmap-com-authentication
source_filename: submitmap-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: searched\nsource: https://submitmap.com/auth.md\ndocs: https://submitmap.com/auth.md\ndocs_pages:\n- https://submitmap.com/auth.md\n- https://submitmap.com/docs/setup/\n- https://submitmap.com/docs/tools/\nsummary:\n  types:\n  - oauth2\n  - http-bearer\n  oauth2_flows:\n  - authorizationCode\n  unauthenticated_access: search_platforms, get_platform and qualify_project answer without a token; account tools need one.\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://submitmap.com/api/oauth/authorize\n    tokenUrl: https://submitmap.com/api/oauth/token\n    scopes: 1\n    pkce: S256 required\n  dynamic_client_registration: POST https://submitmap.com/api/oauth/register (RFC 7591); open and anonymous, public clients, no client secret.\n  discovery:\n  - https://submitmap.com/.well-known/oauth-protected-resource (RFC 9728)\n  - https://submitmap.com/.well-known/oauth-authorization-server\
  \ (RFC 8414)\n  refresh_tokens: true\n  description: Dynamic client registration and PKCE (ADR 0021). See https://submitmap.com/auth.md.\n  sources:\n  - openapi/submitmap-com-openapi.yml\n  - https://submitmap.com/auth.md\n- name: personal-token\n  type: http\n  scheme: bearer\n  format: 'smap_...'\n  description: 'A maker mints a token at https://submitmap.com/app/tokens/. \"It is a bearer token of the same standing as an OAuth access token: Authorization: Bearer smap_...\". Shown once; only a hash is stored.'\n  sources:\n  - https://submitmap.com/auth.md\n  - https://submitmap.com/docs/setup/\nunauthorized_behaviour: Calling an account tool without a token returns 401 with a WWW-Authenticate header naming the resource metadata. On 401 an agent should stop and ask the maker rather than re-register.\nrevocation: The maker revokes a token or an approved client at https://submitmap.com/app/tokens/. Revocation is immediate.\n"
source_yaml_url: https://artifacts.apis.io/submitmap-com/authentication/submitmap-com-authentication.yml
summary_line: oauth2/http-bearer · 2 schemes
tags:
- Company
- Startup Directories
- Product Launch
- Marketing
- MCP
- AI Agents
- Software-as-a-Service
---
