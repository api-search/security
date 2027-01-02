---
anonymous_access: false
api_key_in: []
api_specs:
- filename: assistant-ui-openapi-generated.yml
  format: yaml
  label: Assistant Cloud API
  slug: assistant-ui-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assistant-ui/openapi/_ae-authored/assistant-ui-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: assistant-ui Authentication
name_suffix: Authentication
oauth_flows: []
overview: assistant-ui declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: assistant-ui
provider_slug: assistant-ui
scheme_count: 4
schemes:
- description: 'Project API key sent as Authorization: Bearer sk_aui_proj_…, with Aui-User-Id and Aui-Workspace-Id headers naming the user and workspace. Created and revoked in Settings › API keys; expiry Never, 7 days, 30 days, 90 days or 1 year; stored as SHA-256 hash, shown once.'
  format: sk_aui_proj_<project>_…
  host: https://backend.assistant-api.com
  name: api-key
  scheme: bearer
  type: http
  used_by: server
- bearerFormat: JWT
  description: A JWT signed by your auth provider (Clerk, Auth0, Supabase, Firebase, etc. via auth rules in Settings › Access); its sub is the user. Exchanged for a cloud HS256 token returned in the Authorization response header, valid five minutes.
  host: https://proj-<id>.assistant-api.com
  name: auth-provider-jwt
  scheme: bearer
  type: http
  used_by: browser
- description: POST /v1/auth/tokens/anonymous starts an anonymous visitor session with no credential; POST /v1/auth/tokens/refresh refreshes it (refresh token not rotated, expiry moved to 30 days). Can be disabled per project.
  host: https://proj-<id>.assistant-api.com
  name: anonymous-session
  scheme: bearer
  type: http
  used_by: browser
- description: POST /v1/auth/tokens mints a short-lived access token from a server API key for a given user/workspace, for handing to a client.
  name: backend-access-token
  scheme: bearer
  type: http
slug: assistant-ui-authentication
source_filename: assistant-ui-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource:\n- https://www.assistant-ui.com/docs/cloud/authorization\n- https://www.assistant-ui.com/docs/cloud/api-keys\n- https://www.assistant-ui.com/docs/cloud/api\n- https://www.assistant-ui.com/docs/cloud/api/auth-tokens\ndocs: https://www.assistant-ui.com/docs/cloud/authorization\nschemes:\n- name: api-key\n  type: http\n  scheme: bearer\n  format: sk_aui_proj_<project>_…\n  host: https://backend.assistant-api.com\n  used_by: server\n  description: 'Project API key sent as Authorization: Bearer sk_aui_proj_…, with Aui-User-Id and Aui-Workspace-Id headers\n    naming the user and workspace. Created and revoked in Settings › API keys; expiry Never, 7 days, 30 days, 90 days or 1\n    year; stored as SHA-256 hash, shown once.'\n- name: auth-provider-jwt\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  host: https://proj-<id>.assistant-api.com\n  used_by: browser\n  description: A JWT signed by your auth provider (Clerk, Auth0,\
  \ Supabase, Firebase, etc. via auth rules in Settings › Access);\n    its sub is the user. Exchanged for a cloud HS256 token returned in the Authorization response header, valid five minutes.\n- name: anonymous-session\n  type: http\n  scheme: bearer\n  host: https://proj-<id>.assistant-api.com\n  used_by: browser\n  description: POST /v1/auth/tokens/anonymous starts an anonymous visitor session with no credential; POST /v1/auth/tokens/refresh\n    refreshes it (refresh token not rotated, expiry moved to 30 days). Can be disabled per project.\n- name: backend-access-token\n  type: http\n  scheme: bearer\n  description: POST /v1/auth/tokens mints a short-lived access token from a server API key for a given user/workspace, for\n    handing to a client.\nhost_binding: A credential is accepted only on its own host; elsewhere 403 \"Origin does not match project ID\".\nerrors:\n  '401': Authorization header is missing / must begin with \"Bearer \" / expired or not-yet-valid token\n  '403': Unknown\
  \ or expired API key, invalid token, wrong host, route not permitted for credential\noauth2: Not offered; no OAuth scopes are documented.\n"
source_yaml_url: https://artifacts.apis.io/assistant-ui/authentication/assistant-ui-authentication.yml
summary_line: 4 schemes
tags:
- Company
- AI Agents
- Chat
- React
- TypeScript
- Open Source
- Generative UI
- Developer Tools
- Frontend
---
