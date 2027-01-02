---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mailwarm-account-api-openapi.yml
  format: yaml
  label: Mailwarm Account API
  slug: mailwarm-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-account-api-openapi.yml
- filename: mailwarm-campaigns-api-openapi.yml
  format: yaml
  label: Mailwarm Campaigns API
  slug: mailwarm-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-campaigns-api-openapi.yml
- filename: mailwarm-connection-api-openapi.yml
  format: yaml
  label: Mailwarm Connection API
  slug: mailwarm-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-connection-api-openapi.yml
- filename: mailwarm-content-api-openapi.yml
  format: yaml
  label: Mailwarm Content API
  slug: mailwarm-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-content-api-openapi.yml
- filename: mailwarm-deliverability-api-openapi.yml
  format: yaml
  label: Mailwarm Deliverability API
  slug: mailwarm-deliverability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-deliverability-api-openapi.yml
- filename: mailwarm-inbox-providers-api-openapi.yml
  format: yaml
  label: Mailwarm Inbox providers API
  slug: mailwarm-inbox-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-inbox-providers-api-openapi.yml
- filename: mailwarm-meta-api-openapi.yml
  format: yaml
  label: Mailwarm Meta API
  slug: mailwarm-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-meta-api-openapi.yml
- filename: mailwarm-schedule-api-openapi.yml
  format: yaml
  label: Mailwarm Schedule API
  slug: mailwarm-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-schedule-api-openapi.yml
auth_types:
- http
- oauth2 (MCP connections only)
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Mailwarm Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mailwarm secures its APIs with http and oauth2 (MCP connections only) across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Mailwarm
provider_slug: mailwarm
scheme_count: 2
schemes:
- applies_to: REST API (https://app.mailwarm.com/api/v1)
  bearerFormat: Mailwarm API key
  description: 'An API key created in the team''s API settings, sent as `Authorization: Bearer <key>` (never in the URL). Each key is pinned to one team and carries scopes: `platform:read`, `platform:write`, `platform:credentials` (submitting connection credentials, requires write). Tokens of MCP / OAuth connections are not accepted here.'
  key_in_query: refused ("Keys sent in the URL are refused."; invalid_token reason token_in_query)
  key_management: Team owners and admins create keys under Settings > Manage Team > API & Connected Apps > API Keys, choosing permissions and an optional expiry date. The key is shown only once. Permissions are fixed at creation; revoke in the same place (requests then fail with invalid_token).
  name: apiKey
  scheme: bearer
  sources:
  - openapi/mailwarm-openapi.yml
  - https://app.mailwarm.com/developers/api
  type: http
- applies_to: Remote MCP server (https://app.mailwarm.com/mcp)
  description: MCP clients sign in to Mailwarm in the browser via OAuth and choose a team and the permissions on a consent screen; no API key is needed. These tokens are not accepted by the REST API.
  discovery: https://app.mailwarm.com/.well-known/oauth-protected-resource (answered as JSON in pre-flight)
  name: mcpOAuth
  sources:
  - https://app.mailwarm.com/developers
  - https://app.mailwarm.com/developers/mcp
  type: oauth2
slug: mailwarm-authentication
source_filename: mailwarm-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://app.mailwarm.com/developers/api\ndocs: https://app.mailwarm.com/developers/api\nsummary:\n  types:\n  - http\n  - oauth2 (MCP connections only)\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: Mailwarm API key\n  applies_to: REST API (https://app.mailwarm.com/api/v1)\n  description: 'An API key created in the team''s API settings, sent as `Authorization: Bearer\n    <key>` (never in the URL). Each key is pinned to one team and carries scopes: `platform:read`,\n    `platform:write`, `platform:credentials` (submitting connection credentials, requires write).\n    Tokens of MCP / OAuth connections are not accepted here.'\n  key_management: Team owners and admins create keys under Settings > Manage Team > API & Connected\n    Apps > API Keys, choosing permissions and an optional expiry date. The key is shown only once.\n    Permissions are fixed at creation; revoke in the same place (requests then\
  \ fail with invalid_token).\n  key_in_query: refused (\"Keys sent in the URL are refused.\"; invalid_token reason token_in_query)\n  sources:\n  - openapi/mailwarm-openapi.yml\n  - https://app.mailwarm.com/developers/api\n- name: mcpOAuth\n  type: oauth2\n  applies_to: Remote MCP server (https://app.mailwarm.com/mcp)\n  description: MCP clients sign in to Mailwarm in the browser via OAuth and choose a team and the\n    permissions on a consent screen; no API key is needed. These tokens are not accepted by the REST API.\n  discovery: https://app.mailwarm.com/.well-known/oauth-protected-resource (answered as JSON in pre-flight)\n  sources:\n  - https://app.mailwarm.com/developers\n  - https://app.mailwarm.com/developers/mcp\nscopes_ref: scopes/mailwarm-scopes.yml\nerrors:\n  invalid_token: 401, details.reason one of missing, malformed, token_in_query, unknown, expired,\n    refresh_token, wrong_channel, channel_missing, team_grant_missing, team_grant_ambiguous, token_owner_mismatch,\n  \
  \  team_access_revoked\n  insufficient_scope: 403, details.required_scope\n  subscription_required: 403 — the API and MCP server are only available to teams with an active subscription\n"
source_yaml_url: https://artifacts.apis.io/mailwarm/authentication/mailwarm-authentication.yml
summary_line: http/oauth2 (MCP connections only) · 2 schemes
tags:
- Company
- Email
- Email Deliverability
- Email Warm-up
- Sender Reputation
- Spam Prevention
- Y Combinator
---
