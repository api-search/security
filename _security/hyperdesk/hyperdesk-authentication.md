---
anonymous_access: false
api_key_in: []
api_specs:
- filename: hyperdesk-openapi-generated.yml
  format: yaml
  label: Hyperdesk API
  slug: hyperdesk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdesk/openapi/_ae-authored/hyperdesk-openapi-generated.yml
auth_types: []
description: API keys (hd_live_..., shown once, stored hashed, acting as the person who made them, optionally limited by area scopes) sent as a Bearer token or HTTP Basic username; MCP clients can instead sign in with OAuth through Hyperdesk's sign-in service (Clerk), discovered via RFC 9728 protected-resource metadata.
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Hyperdesk Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hyperdesk declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Hyperdesk
provider_slug: hyperdesk
scheme_count: 4
schemes:
- evidence: Authorization string header required Bearer <API key> , or Basic with the key as the username.
  header: Authorization
  how_to_obtain: API key issued via Hyperdesk account settings (Settings > Claude, MCP and API > Your API keys).
  location: header
  name: Bearer
  type: http-bearer
- evidence: Authorization string header required Bearer <API key> , or Basic with the key as the username.
  header: Authorization
  how_to_obtain: API key issued via Hyperdesk account settings (Settings > Claude, MCP and API > Your API keys).
  location: header
  name: Basic
  type: http-basic
- authorization_server: https://clerk.hyperdesk.com
  evidence: https://hyperdesk.com/docs/mcp
  flows: authorization code (authorization_endpoint https://clerk.hyperdesk.com/oauth/authorize) and device authorization advertised in /.well-known/oauth-authorization-server
  name: OAuth (MCP sign-in)
  protected_resource_metadata: https://platform.hyperdesk.com/.well-known/oauth-protected-resource/api/mcp/v1
  scopes:
  - profile
  - email
  surface: MCP
  type: oauth2
- evidence: https://hyperdesk.com/docs/security
  how_to_obtain: Each organization has its own SCIM token, made by an admin (scim.rotateToken, shown once, stored hashed).
  name: SCIM token
  surface: SCIM 2.0 (https://platform.hyperdesk.com/api/scim/v2)
  type: scim-bearer-token
slug: hyperdesk-authentication
source_filename: hyperdesk-authentication.yml
source_heading: Authentication Profile
source_url: https://hyperdesk.com/docs/api
source_yaml: "generated: '2026-12-09'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://hyperdesk.com/docs/api\nsources:\n- https://hyperdesk.com/docs/api\n- https://hyperdesk.com/docs/mcp\n- https://hyperdesk.com/docs/security\n- https://hyperdesk.com/skills.md\ndescription: API keys (hd_live_..., shown once, stored hashed, acting as the person who made them, optionally limited by area scopes) sent as a Bearer token\n  or HTTP Basic username; MCP clients can instead sign in with OAuth through Hyperdesk's sign-in service (Clerk), discovered via RFC 9728 protected-resource\n  metadata.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Authorization string header required Bearer <API key> , or Basic with the key as the username.\n  location: header\n  header: Authorization\n  how_to_obtain: API key issued via Hyperdesk account settings (Settings > Claude, MCP and API > Your API keys).\n- type: http-basic\n  name: Basic\n  evidence: Authorization string\
  \ header required Bearer <API key> , or Basic with the key as the username.\n  location: header\n  header: Authorization\n  how_to_obtain: API key issued via Hyperdesk account settings (Settings > Claude, MCP and API > Your API keys).\n- type: oauth2\n  name: OAuth (MCP sign-in)\n  surface: MCP\n  authorization_server: https://clerk.hyperdesk.com\n  scopes:\n  - profile\n  - email\n  protected_resource_metadata: https://platform.hyperdesk.com/.well-known/oauth-protected-resource/api/mcp/v1\n  flows: authorization code (authorization_endpoint https://clerk.hyperdesk.com/oauth/authorize) and device authorization advertised in /.well-known/oauth-authorization-server\n  evidence: https://hyperdesk.com/docs/mcp\n- type: scim-bearer-token\n  name: SCIM token\n  surface: SCIM 2.0 (https://platform.hyperdesk.com/api/scim/v2)\n  how_to_obtain: Each organization has its own SCIM token, made by an admin (scim.rotateToken, shown once, stored hashed).\n  evidence: https://hyperdesk.com/docs/security\n\
  docs: https://hyperdesk.com/docs/api\nkey_prefix: hd_live_\nagent_connect:\n  flow: An agent requests access with POST https://platform.hyperdesk.com/api/agent/connect, shows its person an approve_url and user_code, and collects\n    the key with the device_code once the person authorizes (documented, not exercised).\n  evidence: https://hyperdesk.com/skills.md\n"
source_yaml_url: https://artifacts.apis.io/hyperdesk/authentication/hyperdesk-authentication.yml
summary_line: 4 schemes
tags:
- Applicant Tracking
- Recruiting
- Hiring
- Human Resources
- AI Agents
- MCP
- Webhook
- Company
---
