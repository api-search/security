---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pingrobot-io-account-api-openapi.yml
  format: yaml
  label: PingRobot Account API
  slug: pingrobot-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingrobot-io/openapi/pingrobot-io-account-api-openapi.yml
- filename: pingrobot-io-alert-contacts-api-openapi.yml
  format: yaml
  label: PingRobot Alert contacts API
  slug: pingrobot-io-alert-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingrobot-io/openapi/pingrobot-io-alert-contacts-api-openapi.yml
- filename: pingrobot-io-announcements-api-openapi.yml
  format: yaml
  label: PingRobot Announcements API
  slug: pingrobot-io-announcements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingrobot-io/openapi/pingrobot-io-announcements-api-openapi.yml
- filename: pingrobot-io-maintenance-windows-api-openapi.yml
  format: yaml
  label: PingRobot Maintenance windows API
  slug: pingrobot-io-maintenance-windows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingrobot-io/openapi/pingrobot-io-maintenance-windows-api-openapi.yml
- filename: pingrobot-io-monitors-api-openapi.yml
  format: yaml
  label: PingRobot Monitors API
  slug: pingrobot-io-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingrobot-io/openapi/pingrobot-io-monitors-api-openapi.yml
- filename: pingrobot-io-status-pages-api-openapi.yml
  format: yaml
  label: PingRobot Status pages API
  slug: pingrobot-io-status-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingrobot-io/openapi/pingrobot-io-status-pages-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PingRobot Authentication
name_suffix: Authentication
oauth_flows: []
overview: PingRobot secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PingRobot
provider_slug: pingrobot-io
scheme_count: 1
schemes:
- access_levels:
  - can: GET requests only
    name: Read only
  - can: create, change and delete
    name: Read & write
  bearerFormat: pr_live_…
  description: An API key from Settings → API keys.
  format: Bearer pr_live_…
  header: Authorization
  in: header
  name: apiKey
  notes:
  - Keys are created in Settings → API keys and shown only once; only a hash is stored.
  - Up to 10 keys per account; revocation takes effect at once.
  - A key cannot reach billing, account settings or other keys (those need a signed-in app session).
  - The same keys authenticate the remote MCP server at https://pingrobot.io/mcp; OAuth connectors are not supported yet.
  scheme: bearer
  sources:
  - openapi/pingrobot-io-openapi.yml
  type: http
slug: pingrobot-io-authentication
source_filename: pingrobot-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://pingrobot.io/docs/api\n- openapi/pingrobot-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: pr_live_…\n  description: An API key from Settings → API keys.\n  sources:\n  - openapi/pingrobot-io-openapi.yml\n  in: header\n  header: Authorization\n  format: Bearer pr_live_…\n  access_levels:\n  - name: Read only\n    can: GET requests only\n  - name: Read & write\n    can: create, change and delete\n  notes:\n  - Keys are created in Settings → API keys and shown only once; only a hash is stored.\n  - Up to 10 keys per account; revocation takes effect at once.\n  - A key cannot reach billing, account settings or other keys (those need a signed-in app session).\n  - The same keys authenticate the remote MCP server at https://pingrobot.io/mcp; OAuth connectors are not supported yet.\ndocs: https://pingrobot.io/docs/api\n"
source_yaml_url: https://artifacts.apis.io/pingrobot-io/authentication/pingrobot-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Uptime Monitoring
- Monitoring
- Status Pages
- Alerting
- Webhook
- MCP
- DevOps
- SSL Monitoring
---
