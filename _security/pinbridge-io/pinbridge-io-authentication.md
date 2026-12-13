---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pinbridge-io-activity-logs-api-openapi.yml
  format: yaml
  label: PinBridge Activity Logs API
  slug: pinbridge-io-activity-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-activity-logs-api-openapi.yml
- filename: pinbridge-io-analytics-api-openapi.yml
  format: yaml
  label: PinBridge Analytics API
  slug: pinbridge-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-analytics-api-openapi.yml
- filename: pinbridge-io-api-keys-api-openapi.yml
  format: yaml
  label: PinBridge API Keys API
  slug: pinbridge-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-api-keys-api-openapi.yml
- filename: pinbridge-io-assets-api-openapi.yml
  format: yaml
  label: PinBridge Assets API
  slug: pinbridge-io-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-assets-api-openapi.yml
- filename: pinbridge-io-auth-api-openapi.yml
  format: yaml
  label: PinBridge Auth API
  slug: pinbridge-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-auth-api-openapi.yml
- filename: pinbridge-io-billing-api-openapi.yml
  format: yaml
  label: PinBridge Billing API
  slug: pinbridge-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-billing-api-openapi.yml
- filename: pinbridge-io-dashboard-api-openapi.yml
  format: yaml
  label: PinBridge Dashboard API
  slug: pinbridge-io-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-dashboard-api-openapi.yml
- filename: pinbridge-io-email-preferences-api-openapi.yml
  format: yaml
  label: PinBridge Email Preferences API
  slug: pinbridge-io-email-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-email-preferences-api-openapi.yml
- filename: pinbridge-io-jobs-api-openapi.yml
  format: yaml
  label: PinBridge Jobs API
  slug: pinbridge-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-jobs-api-openapi.yml
- filename: pinbridge-io-link-domains-api-openapi.yml
  format: yaml
  label: PinBridge Link domains API
  slug: pinbridge-io-link-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-link-domains-api-openapi.yml
- filename: pinbridge-io-mcp-api-openapi.yml
  format: yaml
  label: PinBridge MCP API
  slug: pinbridge-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-mcp-api-openapi.yml
- filename: pinbridge-io-pins-api-openapi.yml
  format: yaml
  label: PinBridge Pins API
  slug: pinbridge-io-pins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-pins-api-openapi.yml
- filename: pinbridge-io-pinterest-api-openapi.yml
  format: yaml
  label: PinBridge Pinterest API
  slug: pinbridge-io-pinterest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-pinterest-api-openapi.yml
- filename: pinbridge-io-projects-api-openapi.yml
  format: yaml
  label: PinBridge Projects API
  slug: pinbridge-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-projects-api-openapi.yml
- filename: pinbridge-io-rate-limiting-api-openapi.yml
  format: yaml
  label: PinBridge Rate Limiting API
  slug: pinbridge-io-rate-limiting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-rate-limiting-api-openapi.yml
- filename: pinbridge-io-schedules-api-openapi.yml
  format: yaml
  label: PinBridge Schedules API
  slug: pinbridge-io-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-schedules-api-openapi.yml
- filename: pinbridge-io-team-api-openapi.yml
  format: yaml
  label: PinBridge Team API
  slug: pinbridge-io-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-team-api-openapi.yml
- filename: pinbridge-io-webhooks-api-openapi.yml
  format: yaml
  label: PinBridge Webhooks API
  slug: pinbridge-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-webhooks-api-openapi.yml
auth_types: []
description: 'PinBridge supports two authentication methods: a JWT bearer token for user sessions and an API key for server‑to‑server calls.'
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PinBridge Authentication
name_suffix: Authentication
oauth_flows: []
overview: PinBridge declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PinBridge
provider_slug: pinbridge-io
scheme_count: 2
schemes:
- evidence: 'A user-session JWT is sent as Authorization: Bearer <token> .'
  header: Authorization
  how_to_obtain: Obtain a JWT by POST /v1/auth/register or POST /v1/auth/login and use the returned access_token.
  location: header
  name: JWT
  type: http-bearer
- evidence: An API key is sent in the X-API-Key header and works for all publishing and read endpoints.
  header: X-API-Key
  how_to_obtain: Create an API key via POST /v1/api-keys (requires an existing JWT for authentication).
  location: header
  name: API key
  type: apiKey
slug: pinbridge-io-authentication
source_filename: pinbridge-io-authentication.yml
source_heading: Authentication Profile
source_url: https://www.pinbridge.io/docs/authentication/
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.pinbridge.io/docs/authentication/\nsources:\n- https://www.pinbridge.io/docs/authentication/\n- https://www.pinbridge.io/docs/troubleshooting/invalid-api-key-401/\n- https://www.pinbridge.io/docs/api/api-keys/\n- https://api.pinbridge.io/docs#/API%20Keys\ndescription: 'PinBridge supports two authentication methods: a JWT bearer token for user sessions and an API key for server‑to‑server calls.'\nschemes:\n- type: http-bearer\n  name: JWT\n  evidence: 'A user-session JWT is sent as Authorization: Bearer <token> .'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain a JWT by POST /v1/auth/register or POST /v1/auth/login and use the returned access_token.\n- type: apiKey\n  name: API key\n  evidence: An API key is sent in the X-API-Key header and works for all publishing and read endpoints.\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create\
  \ an API key via POST /v1/api-keys (requires an existing JWT for authentication).\ndocs: https://www.pinbridge.io/docs/authentication/\n"
source_yaml_url: https://artifacts.apis.io/pinbridge-io/authentication/pinbridge-io-authentication.yml
summary_line: 2 schemes
tags:
- Pinterest
- Social Media Publishing
- Automation
- AI Assistant
- E-Commerce
- Agency Tools
---
