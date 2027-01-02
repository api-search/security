---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ideario-io-collections-api-openapi.yml
  format: yaml
  label: Ideario Collections API
  slug: ideario-io-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ideario-io/openapi/ideario-io-collections-api-openapi.yml
- filename: ideario-io-ideas-api-openapi.yml
  format: yaml
  label: Ideario Ideas API
  slug: ideario-io-ideas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ideario-io/openapi/ideario-io-ideas-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Ideario Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ideario secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Ideario
provider_slug: ideario-io
scheme_count: 2
schemes:
- description: An API key from Account › Developer in Ideario.
  format: Bearer ido_<key>
  header: Authorization
  in: header
  key_prefix: ido_
  name: bearer
  obtain: In Ideario, open Account › Developer and make a key. It is shown only once.
  plan_required: Pro
  revocation: Revoke a key any time and it stops working right away.
  scheme: bearer
  sources:
  - openapi/ideario-io-openapi.yml
  type: http
- applies_to: https://app.ideario.io/api/mcp
  authorization_servers:
  - https://app.ideario.io/api/auth
  description: The MCP server needs no key - the user signs in to Ideario and chooses what the assistant may do; connected apps are listed in Account › Connected apps.
  dpop_signing_alg_values_supported:
  - EdDSA
  - ES256
  - ES512
  - PS256
  - RS256
  name: mcp-oauth
  protected_resource_metadata: https://app.ideario.io/.well-known/oauth-protected-resource
  scopes:
  - ideas:read
  - ideas:write
  sources:
  - https://ideario.io/developers
  - https://app.ideario.io/.well-known/oauth-protected-resource
  type: oauth2
slug: ideario-io-authentication
source_filename: ideario-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://ideario.io/developers\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: An API key from Account › Developer in Ideario.\n  sources:\n  - openapi/ideario-io-openapi.yml\n  in: header\n  header: Authorization\n  format: Bearer ido_<key>\n  key_prefix: ido_\n  obtain: In Ideario, open Account › Developer and make a key. It is shown only once.\n  plan_required: Pro\n  revocation: Revoke a key any time and it stops working right away.\n- name: mcp-oauth\n  type: oauth2\n  applies_to: https://app.ideario.io/api/mcp\n  description: The MCP server needs no key - the user signs in to Ideario and chooses what the assistant may do; connected apps are listed in Account › Connected apps.\n  protected_resource_metadata: https://app.ideario.io/.well-known/oauth-protected-resource\n  authorization_servers:\n  - https://app.ideario.io/api/auth\n  scopes:\n  - ideas:read\n\
  \  - ideas:write\n  dpop_signing_alg_values_supported:\n  - EdDSA\n  - ES256\n  - ES512\n  - PS256\n  - RS256\n  sources:\n  - https://ideario.io/developers\n  - https://app.ideario.io/.well-known/oauth-protected-resource\ndocs: https://ideario.io/developers\ndocs_also:\n- https://ideario.io/help/api-keys\n"
source_yaml_url: https://artifacts.apis.io/ideario-io/authentication/ideario-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Ideas
- Productivity
- Writing
- Artificial Intelligence
- MCP
- Note Taking
- Planning
---
