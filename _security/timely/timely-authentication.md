---
anonymous_access: false
api_key_in: []
api_specs:
- filename: timely-bulk-operations-api-openapi.yml
  format: yaml
  label: Timely (Memory AS) Bulk Operations API
  slug: timely-bulk-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timely/openapi/timely-bulk-operations-api-openapi.yml
- filename: timely-clients-api-openapi.yml
  format: yaml
  label: Timely (Memory AS) Clients API
  slug: timely-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timely/openapi/timely-clients-api-openapi.yml
- filename: timely-compliance-api-openapi.yml
  format: yaml
  label: Timely (Memory AS) Compliance API
  slug: timely-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timely/openapi/timely-compliance-api-openapi.yml
- filename: timely-day-properties-api-openapi.yml
  format: yaml
  label: Timely (Memory AS) Day Properties API
  slug: timely-day-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timely/openapi/timely-day-properties-api-openapi.yml
- filename: timely-event-states-api-openapi.yml
  format: yaml
  label: Timely (Memory AS) Event States API
  slug: timely-event-states-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timely/openapi/timely-event-states-api-openapi.yml
- filename: timely-event-timers-api-openapi.yml
  format: yaml
  label: Timely (Memory AS) Event Timers API
  slug: timely-event-timers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timely/openapi/timely-event-timers-api-openapi.yml
- filename: timely-events-api-openapi.yml
  format: yaml
  label: Timely (Memory AS) Events API
  slug: timely-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timely/openapi/timely-events-api-openapi.yml
- filename: timely-forecasts-tasks-api-openapi.yml
  format: yaml
  label: Timely (Memory AS) Forecasts (Tasks) API
  slug: timely-forecasts-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timely/openapi/timely-forecasts-tasks-api-openapi.yml
- filename: timely-insights-api-openapi.yml
  format: yaml
  label: Timely (Memory AS) Insights API
  slug: timely-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timely/openapi/timely-insights-api-openapi.yml
- filename: timely-linked-work-items-api-openapi.yml
  format: yaml
  label: Timely (Memory AS) Linked Work Items API
  slug: timely-linked-work-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timely/openapi/timely-linked-work-items-api-openapi.yml
- filename: timely-oauth-api-openapi.yml
  format: yaml
  label: Timely (Memory AS) OAuth API
  slug: timely-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timely/openapi/timely-oauth-api-openapi.yml
- filename: timely-permissions-api-openapi.yml
  format: yaml
  label: Timely (Memory AS) Permissions API
  slug: timely-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timely/openapi/timely-permissions-api-openapi.yml
- filename: timely-projects-api-openapi.yml
  format: yaml
  label: Timely (Memory AS) Projects API
  slug: timely-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timely/openapi/timely-projects-api-openapi.yml
- filename: timely-reports-api-openapi.yml
  format: yaml
  label: Timely (Memory AS) Reports API
  slug: timely-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timely/openapi/timely-reports-api-openapi.yml
- filename: timely-roles-api-openapi.yml
  format: yaml
  label: Timely (Memory AS) Roles API
  slug: timely-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timely/openapi/timely-roles-api-openapi.yml
- filename: timely-tags-api-openapi.yml
  format: yaml
  label: Timely (Memory AS) Tags API
  slug: timely-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timely/openapi/timely-tags-api-openapi.yml
- filename: timely-teams-api-openapi.yml
  format: yaml
  label: Timely (Memory AS) Teams API
  slug: timely-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timely/openapi/timely-teams-api-openapi.yml
- filename: timely-user-capacities-api-openapi.yml
  format: yaml
  label: Timely (Memory AS) User Capacities API
  slug: timely-user-capacities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timely/openapi/timely-user-capacities-api-openapi.yml
- filename: timely-users-api-openapi.yml
  format: yaml
  label: Timely (Memory AS) Users API
  slug: timely-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timely/openapi/timely-users-api-openapi.yml
- filename: timely-webhook-events-api-openapi.yml
  format: yaml
  label: Timely (Memory AS) Webhook Events API
  slug: timely-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timely/openapi/timely-webhook-events-api-openapi.yml
- filename: timely-webhooks-api-openapi.yml
  format: yaml
  label: Timely (Memory AS) Webhooks API
  slug: timely-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timely/openapi/timely-webhooks-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Timely (Memory AS) Authentication
name_suffix: Authentication
oauth_flows: []
overview: Timely (Memory AS) declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Timely (Memory AS)
provider_slug: timely
scheme_count: 2
schemes:
- description: This API uses OAuth 2.0 for authentication.
  flows:
    authorizationCode:
      authorizationUrl: http://api.timelyapp.local:3002/1.1/oauth/authorize
      scopes:
        manage: Grants access
      tokenUrl: http://api.timelyapp.local:3002/1.1/oauth/token
  type: oauth2
- description: Bearer token authentication. Tokens can be obtained via OAuth2 or from the docs login.
  scheme: bearer
  type: http
slug: timely-authentication
source_filename: timely-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-10-28'\nmethod: searched\nsource: https://developer.timely.com/\nschemes:\n  - type: oauth2\n    description: This API uses OAuth 2.0 for authentication.\n    flows:\n      authorizationCode:\n        authorizationUrl: http://api.timelyapp.local:3002/1.1/oauth/authorize\n        tokenUrl: http://api.timelyapp.local:3002/1.1/oauth/token\n        scopes:\n          manage: Grants access\n  - type: http\n    scheme: bearer\n    description: Bearer token authentication. Tokens can be obtained via OAuth2 or from the docs login.\n"
source_yaml_url: https://artifacts.apis.io/timely/authentication/timely-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Time Tracking
- Artificial Intelligence
- Software-as-a-Service
- Productivity
---
