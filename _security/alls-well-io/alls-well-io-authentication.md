---
anonymous_access: false
api_key_in: []
api_specs:
- filename: alls-well-io-badges-api-openapi.yml
  format: yaml
  label: All's Well Badges API
  slug: alls-well-io-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-badges-api-openapi.yml
- filename: alls-well-io-checks-api-openapi.yml
  format: yaml
  label: All's Well Checks API
  slug: alls-well-io-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-checks-api-openapi.yml
- filename: alls-well-io-heartbeats-api-openapi.yml
  format: yaml
  label: All's Well Heartbeats API
  slug: alls-well-io-heartbeats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-heartbeats-api-openapi.yml
- filename: alls-well-io-incidents-api-openapi.yml
  format: yaml
  label: All's Well Incidents API
  slug: alls-well-io-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-incidents-api-openapi.yml
- filename: alls-well-io-monitors-api-openapi.yml
  format: yaml
  label: All's Well Monitors API
  slug: alls-well-io-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-monitors-api-openapi.yml
- filename: alls-well-io-notification-contacts-api-openapi.yml
  format: yaml
  label: All's Well Notification contacts API
  slug: alls-well-io-notification-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-notification-contacts-api-openapi.yml
- filename: alls-well-io-projects-api-openapi.yml
  format: yaml
  label: All's Well Projects API
  slug: alls-well-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-projects-api-openapi.yml
- filename: alls-well-io-teams-api-openapi.yml
  format: yaml
  label: All's Well Teams API
  slug: alls-well-io-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-teams-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: All's Well Authentication
name_suffix: Authentication
oauth_flows: []
overview: All's Well secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: All's Well
provider_slug: alls-well-io
scheme_count: 2
schemes:
- description: 'A team API token, sent as `Authorization: Bearer <token>`. An Owner or Admin creates tokens in

    Settings, API tokens; each token is pinned to the team that was current when it was made and acts

    with its creator''s role in that team. Tokens don''t expire: revoke one on the same page, and replace

    it by creating a new token, switching your client to it, then revoking the old one.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/alls-well-io-openapi.yml
  type: http
- applies_to: MCP server only
  dynamic_client_registration: https://alls-well.io/oauth/register
  flows:
  - authorization_code (PKCE S256)
  - refresh_token
  metadata:
  - https://alls-well.io/.well-known/oauth-protected-resource
  - https://alls-well.io/.well-known/oauth-authorization-server
  name: mcp-oauth
  scopes:
  - mcp:use
  sources:
  - https://alls-well.io/docs/api/connect-an-ai-client
  type: oauth2
slug: alls-well-io-authentication
source_filename: alls-well-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://alls-well.io/docs/api/authentication\n- openapi/alls-well-io-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'A team API token, sent as `Authorization: Bearer <token>`. An Owner or Admin creates tokens in\n\n    Settings, API tokens; each token is pinned to the team that was current when it was made and acts\n\n    with its creator''s role in that team. Tokens don''t expire: revoke one on the same page, and replace\n\n    it by creating a new token, switching your client to it, then revoking the old one.'\n  sources:\n  - openapi/alls-well-io-openapi.yml\n- name: mcp-oauth\n  type: oauth2\n  applies_to: MCP server only\n  flows:\n  - authorization_code (PKCE S256)\n  - refresh_token\n  dynamic_client_registration: https://alls-well.io/oauth/register\n  metadata:\n  - https://alls-well.io/.well-known/oauth-protected-resource\n  - https://alls-well.io/.well-known/oauth-authorization-server\n\
  \  scopes:\n  - mcp:use\n  sources:\n  - https://alls-well.io/docs/api/connect-an-ai-client\ndocs: https://alls-well.io/docs/api/authentication\ntoken:\n  header: 'Authorization: Bearer <token>'\n  created_in: Settings, API tokens (Owner or Admin)\n  shown: once; only a hash is stored\n  team_pinned: true\n  expiry: Tokens don't expire\n  revocation: Revoke in Settings, API tokens; stops working at once\n  roles:\n    Owner: read, write, secrets shown\n    Admin: read, write, secrets shown\n    Viewer: read only; writes return 403; secrets masked\n  env_var: ALLS_WELL_TOKEN\nunauthenticated_operations:\n- sendHeartbeat\n- sendHeartbeatWithGet\n- getMonitorBadge\n"
source_yaml_url: https://artifacts.apis.io/alls-well-io/authentication/alls-well-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Uptime Monitoring
- Status Pages
- Incident Management
- Heartbeat Monitoring
- SSL Monitoring
- Observability
- MCP
- Alerting
---
