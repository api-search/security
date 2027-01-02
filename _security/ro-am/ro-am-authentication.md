---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ro-am-app-api-openapi.yml
  format: yaml
  label: Roam App API
  slug: ro-am-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-app-api-openapi.yml
- filename: ro-am-attendance-api-openapi.yml
  format: yaml
  label: Roam Attendance API
  slug: ro-am-attendance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-attendance-api-openapi.yml
- filename: ro-am-chat-api-openapi.yml
  format: yaml
  label: Roam Chat API
  slug: ro-am-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-chat-api-openapi.yml
- filename: ro-am-folders-api-openapi.yml
  format: yaml
  label: Roam Folders API
  slug: ro-am-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-folders-api-openapi.yml
- filename: ro-am-guest-badges-api-openapi.yml
  format: yaml
  label: Roam Guest Badges API
  slug: ro-am-guest-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-guest-badges-api-openapi.yml
- filename: ro-am-guests-api-openapi.yml
  format: yaml
  label: Roam Guests API
  slug: ro-am-guests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-guests-api-openapi.yml
- filename: ro-am-magicasts-api-openapi.yml
  format: yaml
  label: Roam Magicasts API
  slug: ro-am-magicasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-magicasts-api-openapi.yml
- filename: ro-am-meetings-api-openapi.yml
  format: yaml
  label: Roam Meetings API
  slug: ro-am-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-meetings-api-openapi.yml
- filename: ro-am-metadata-api-openapi.yml
  format: yaml
  label: Roam Metadata API
  slug: ro-am-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-metadata-api-openapi.yml
- filename: ro-am-ticker-api-openapi.yml
  format: yaml
  label: Roam Ticker API
  slug: ro-am-ticker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-ticker-api-openapi.yml
- filename: ro-am-w-n-points-api-openapi.yml
  format: yaml
  label: Roam W!N Points API
  slug: ro-am-w-n-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-w-n-points-api-openapi.yml
- filename: ro-am-webhook-deliveries-api-openapi.yml
  format: yaml
  label: Roam Webhook.deliveries API
  slug: ro-am-webhook-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-webhook-deliveries-api-openapi.yml
- filename: ro-am-webhook-list-api-openapi.yml
  format: yaml
  label: Roam Webhook.list API
  slug: ro-am-webhook-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-webhook-list-api-openapi.yml
- filename: ro-am-webhook-subscribe-api-openapi.yml
  format: yaml
  label: Roam Webhook.subscribe API
  slug: ro-am-webhook-subscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-webhook-subscribe-api-openapi.yml
- filename: ro-am-webhook-unsubscribe-api-openapi.yml
  format: yaml
  label: Roam Webhook.unsubscribe API
  slug: ro-am-webhook-unsubscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-webhook-unsubscribe-api-openapi.yml
- filename: ro-am-events-api-openapi.yml
  format: yaml
  label: Roam Events API
  slug: ro-am-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-events-api-openapi.yml
- filename: ro-am-groups-api-openapi.yml
  format: yaml
  label: Roam Groups API
  slug: ro-am-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-groups-api-openapi.yml
- filename: ro-am-users-api-openapi.yml
  format: yaml
  label: Roam Users API
  slug: ro-am-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-users-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Roam Authentication
name_suffix: Authentication
oauth_flows: []
overview: Roam secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Roam
provider_slug: ro-am
scheme_count: 1
schemes:
- description: 'Pass your API Key or OAuth access token as a Bearer token.

    Example: `Authorization: Bearer <token>`'
  name: bearer
  scheme: bearer
  sources:
  - openapi/ro-am-chat-v0-api-openapi.yml
  - openapi/ro-am-chat-v1-api-openapi.yml
  - openapi/ro-am-onair-api-openapi.yml
  - openapi/ro-am-webhooks-v1-api-openapi.yml
  type: http
slug: ro-am-authentication
source_filename: ro-am-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/ro-am-chat-v0-api-openapi.yml, openapi/ro-am-chat-v1-api-openapi.yml, openapi/ro-am-onair-api-openapi.yml,\n  openapi/ro-am-webhooks-v1-api-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: |-\n    Pass your API Key or OAuth access token as a Bearer token.\n    Example: `Authorization: Bearer <token>`\n  sources:\n  - openapi/ro-am-chat-v0-api-openapi.yml\n  - openapi/ro-am-chat-v1-api-openapi.yml\n  - openapi/ro-am-onair-api-openapi.yml\n  - openapi/ro-am-webhooks-v1-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/ro-am/authentication/ro-am-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Virtual Office
- Remote Work
- Video Conferencing
- Messaging
- Meetings
- Collaboration
- Artificial Intelligence
- MCP
- SCIM
- Webhook
---
