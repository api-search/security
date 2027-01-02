---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: checkflow-io-auth-api-openapi.yml
  format: yaml
  label: CheckFlow Auth API
  slug: checkflow-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-auth-api-openapi.yml
- filename: checkflow-io-authentication-api-openapi.yml
  format: yaml
  label: CheckFlow Authentication API
  slug: checkflow-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-authentication-api-openapi.yml
- filename: checkflow-io-checklist-api-openapi.yml
  format: yaml
  label: CheckFlow Checklist API
  slug: checkflow-io-checklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-checklist-api-openapi.yml
- filename: checkflow-io-checklists-api-openapi.yml
  format: yaml
  label: CheckFlow Checklists API
  slug: checkflow-io-checklists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-checklists-api-openapi.yml
- filename: checkflow-io-devices-api-openapi.yml
  format: yaml
  label: CheckFlow Devices API
  slug: checkflow-io-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-devices-api-openapi.yml
- filename: checkflow-io-drafts-api-openapi.yml
  format: yaml
  label: CheckFlow Drafts API
  slug: checkflow-io-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-drafts-api-openapi.yml
- filename: checkflow-io-members-api-openapi.yml
  format: yaml
  label: CheckFlow Members API
  slug: checkflow-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-members-api-openapi.yml
- filename: checkflow-io-notifications-api-openapi.yml
  format: yaml
  label: CheckFlow Notifications API
  slug: checkflow-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-notifications-api-openapi.yml
- filename: checkflow-io-schedules-api-openapi.yml
  format: yaml
  label: CheckFlow Schedules API
  slug: checkflow-io-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-schedules-api-openapi.yml
- filename: checkflow-io-schema-api-openapi.yml
  format: yaml
  label: CheckFlow Schema API
  slug: checkflow-io-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-schema-api-openapi.yml
- filename: checkflow-io-sync-api-openapi.yml
  format: yaml
  label: CheckFlow Sync API
  slug: checkflow-io-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-sync-api-openapi.yml
- filename: checkflow-io-tags-api-openapi.yml
  format: yaml
  label: CheckFlow Tags API
  slug: checkflow-io-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-tags-api-openapi.yml
- filename: checkflow-io-task-api-openapi.yml
  format: yaml
  label: CheckFlow Task API
  slug: checkflow-io-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-task-api-openapi.yml
- filename: checkflow-io-tasks-api-openapi.yml
  format: yaml
  label: CheckFlow Tasks API
  slug: checkflow-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-tasks-api-openapi.yml
- filename: checkflow-io-team-api-openapi.yml
  format: yaml
  label: CheckFlow Team API
  slug: checkflow-io-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-team-api-openapi.yml
- filename: checkflow-io-template-api-openapi.yml
  format: yaml
  label: CheckFlow Template API
  slug: checkflow-io-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-template-api-openapi.yml
- filename: checkflow-io-templates-api-openapi.yml
  format: yaml
  label: CheckFlow Templates API
  slug: checkflow-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-templates-api-openapi.yml
- filename: checkflow-io-webhook-api-openapi.yml
  format: yaml
  label: CheckFlow Web Hook API
  slug: checkflow-io-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-webhook-api-openapi.yml
- filename: checkflow-io-webhooks-api-openapi.yml
  format: yaml
  label: CheckFlow Webhooks API
  slug: checkflow-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-webhooks-api-openapi.yml
- filename: checkflow-io-workspace-api-openapi.yml
  format: yaml
  label: CheckFlow Workspace API
  slug: checkflow-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-workspace-api-openapi.yml
- filename: checkflow-io-datasets-api-openapi.yml
  format: yaml
  label: CheckFlow Datasets API
  slug: checkflow-io-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-datasets-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: CheckFlow Authentication
name_suffix: Authentication
oauth_flows: []
overview: CheckFlow secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: CheckFlow
provider_slug: checkflow-io
scheme_count: 3
schemes:
- applies_to:
  - REST API v3
  - legacy API
  - MCP server
  in: header
  issuance: Administrators create keys on the API & Integrations tab of Team Management; each key acts as one member or as the workspace.
  name: apiKey
  parameter: X-API-KEY
  sources:
  - openapi/checkflow-io-openapi.yml
  - https://docs.checkflow.io/docs/api-v3/authentication
  test_endpoint: GET /v3/auth/test
  type: apiKey
- applies_to:
  - REST API v3
  description: 'A client that can only send a bearer token may send the same API key as Authorization: Bearer <key>.'
  name: bearerApiKey
  scheme: bearer
  sources:
  - openapi/checkflow-io-openapi.yml info.description
  type: http
- applies_to:
  - MCP server
  flows:
    authorizationCode:
      authorizationUrl: https://app.checkflow.io/oauth/authorize
      refreshUrl: https://app.checkflow.io/oauth/token
      scopes:
        mcp: MCP server access
      tokenUrl: https://app.checkflow.io/oauth/token
  name: mcpOAuth
  pkce: S256
  registration_endpoint: https://app.checkflow.io/oauth/register
  sources:
  - https://app.checkflow.io/.well-known/oauth-authorization-server
  - https://api.checkflow.io/.well-known/oauth-protected-resource
  token_lifetime: 'Access tokens are refreshed after an hour (ACCESS_TOKEN_EXPIRED: more than an hour old).'
  type: oauth2
slug: checkflow-io-authentication
source_filename: checkflow-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.checkflow.io/docs/api-v3/authentication\ndocs: https://docs.checkflow.io/docs/api-v3/authentication\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  note: 'There is no version header, and the REST API takes no OAuth tokens: signing in is for the MCP server only.'\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-KEY\n  applies_to:\n  - REST API v3\n  - legacy API\n  - MCP server\n  sources:\n  - openapi/checkflow-io-openapi.yml\n  - https://docs.checkflow.io/docs/api-v3/authentication\n  issuance: Administrators create keys on the API & Integrations tab of Team Management; each key acts as one member or as the workspace.\n  test_endpoint: GET /v3/auth/test\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  applies_to:\n  - REST API v3\n  description: 'A client that can only send a bearer token may send the same API key as Authorization: Bearer <key>.'\n\
  \  sources:\n  - openapi/checkflow-io-openapi.yml info.description\n- name: mcpOAuth\n  type: oauth2\n  applies_to:\n  - MCP server\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.checkflow.io/oauth/authorize\n      tokenUrl: https://app.checkflow.io/oauth/token\n      refreshUrl: https://app.checkflow.io/oauth/token\n      scopes:\n        mcp: MCP server access\n  pkce: S256\n  registration_endpoint: https://app.checkflow.io/oauth/register\n  token_lifetime: 'Access tokens are refreshed after an hour (ACCESS_TOKEN_EXPIRED: more than an hour old).'\n  sources:\n  - https://app.checkflow.io/.well-known/oauth-authorization-server\n  - https://api.checkflow.io/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/checkflow-io/authentication/checkflow-io-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Checklists
- Process Management
- Workflows
- Standard Operating Procedures
- Onboarding
- Compliance
- Task Management
- MCP
- Webhook
---
