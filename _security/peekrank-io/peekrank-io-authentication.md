---
anonymous_access: false
api_key_in: []
api_specs:
- filename: peekrank-io-openapi-generated.yml
  format: yaml
  label: PeekRank REST API
  slug: peekrank-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peekrank-io/openapi/_ae-authored/peekrank-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PeekRank Authentication
name_suffix: Authentication
oauth_flows: []
overview: PeekRank declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PeekRank
provider_slug: peekrank-io
scheme_count: 2
schemes:
- applies_to:
  - REST API
  - MCP server
  - CLI
  format: lk_live_…
  name: apiKeyBearer
  note: Workspace API key created by owners/admins, shown once; acts as its creator; Read only or Read + billed tools with per-call and per-day limits.
  scheme: bearer
  type: http
- applies_to:
  - MCP server
  - CLI
  flows:
    authorizationCode:
      authorizationUrl: https://app.peekrank.io (see authorization server metadata)
      pkce: S256
  issuer: https://app.peekrank.io
  metadata: https://app.peekrank.io/.well-known/oauth-authorization-server
  name: oauth2
  protected_resource: https://app.peekrank.io/.well-known/oauth-protected-resource
  registration_endpoint: https://app.peekrank.io/oauth/register
  scopes:
  - peekrank:read
  - peekrank:run
  - peekrank:manage
  - offline_access
  type: oauth2
slug: peekrank-io-authentication
source_filename: peekrank-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.peekrank.io/llms.mdx/ai/access.md\ndocs: https://docs.peekrank.io/ai/access/\nschemes:\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  format: lk_live_…\n  applies_to:\n  - REST API\n  - MCP server\n  - CLI\n  note: Workspace API key created by owners/admins, shown once; acts as its creator; Read only or Read + billed tools with per-call and per-day limits.\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.peekrank.io (see authorization server metadata)\n      pkce: S256\n  issuer: https://app.peekrank.io\n  metadata: https://app.peekrank.io/.well-known/oauth-authorization-server\n  protected_resource: https://app.peekrank.io/.well-known/oauth-protected-resource\n  registration_endpoint: https://app.peekrank.io/oauth/register\n  scopes:\n  - peekrank:read\n  - peekrank:run\n  - peekrank:manage\n  - offline_access\n  applies_to:\n  - MCP server\n  - CLI\n"
source_yaml_url: https://artifacts.apis.io/peekrank-io/authentication/peekrank-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- SEO
- Rank Tracking
- Keyword Research
- Backlinks
- AI Visibility
- MCP
- Marketing
---
