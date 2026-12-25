---
anonymous_access: false
api_key_in: []
api_specs:
- filename: wattson-health-actions-api-openapi.yml
  format: yaml
  label: Wattson Health Actions API
  slug: wattson-health-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-actions-api-openapi.yml
- filename: wattson-health-automations-api-openapi.yml
  format: yaml
  label: Wattson Health Automations API
  slug: wattson-health-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-automations-api-openapi.yml
- filename: wattson-health-capabilities-api-openapi.yml
  format: yaml
  label: Wattson Health Capabilities API
  slug: wattson-health-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-capabilities-api-openapi.yml
- filename: wattson-health-communication-records-api-openapi.yml
  format: yaml
  label: Wattson Health Communication Records API
  slug: wattson-health-communication-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-communication-records-api-openapi.yml
- filename: wattson-health-configured-capabilities-api-openapi.yml
  format: yaml
  label: Wattson Health Configured Capabilities API
  slug: wattson-health-configured-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-configured-capabilities-api-openapi.yml
- filename: wattson-health-connections-api-openapi.yml
  format: yaml
  label: Wattson Health Connections API
  slug: wattson-health-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-connections-api-openapi.yml
- filename: wattson-health-organization-api-openapi.yml
  format: yaml
  label: Wattson Health Organization API
  slug: wattson-health-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-organization-api-openapi.yml
- filename: wattson-health-pipedream-api-openapi.yml
  format: yaml
  label: Wattson Health Pipedream API
  slug: wattson-health-pipedream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-pipedream-api-openapi.yml
- filename: wattson-health-recipes-api-openapi.yml
  format: yaml
  label: Wattson Health Recipes API
  slug: wattson-health-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-recipes-api-openapi.yml
- filename: wattson-health-run-groups-api-openapi.yml
  format: yaml
  label: Wattson Health Run Groups API
  slug: wattson-health-run-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-run-groups-api-openapi.yml
- filename: wattson-health-runs-api-openapi.yml
  format: yaml
  label: Wattson Health Runs API
  slug: wattson-health-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-runs-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Wattson Health Authentication
name_suffix: Authentication
oauth_flows: []
overview: Wattson Health secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Wattson Health
provider_slug: wattson-health
scheme_count: 1
schemes:
- description: Use an organization API key from API access in workspace settings.
  expiration: A null `access_key.expires_at` on GET /api/public/v1/organization/ means no scheduled expiration.
  header: 'Authorization: Bearer <organization API key>'
  issuance: Created per workspace in API access (https://app.tremi.ai/settings/api) by an organization administrator.
  key_prefix_text: Production keys start with `wk_live_`. If an older credential has no prefix, rotate it in API access and update your integrations.
  key_prefixes:
    live: wk_live_
  name: organizationApiKeyAuth
  rotation: Rotating the secret on an existing API key preserves its identity and idempotency replay scope.
  scheme: bearer
  sources:
  - openapi/wattson-health-tremi-automation-openapi.yml
  - https://app.tremi.ai/api/public/v1/guides/first-request/
  - https://app.tremi.ai/api/public/v1/guides/errors-and-retries/
  storage: Keys are stored as a hash server-side (https://www.tremi.ai/security); keep keys on trusted servers.
  type: http
slug: wattson-health-authentication
source_filename: wattson-health-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://app.tremi.ai/api/public/v1/guides/first-request/\ndocs: https://app.tremi.ai/api/public/v1/guides/first-request/\nsummary:\n  types:\n  - http\nschemes:\n- name: organizationApiKeyAuth\n  type: http\n  scheme: bearer\n  description: Use an organization API key from API access in workspace settings.\n  header: 'Authorization: Bearer <organization API key>'\n  key_prefixes:\n    live: wk_live_\n  key_prefix_text: Production keys start with `wk_live_`. If an older credential has no prefix, rotate it in API access and update your integrations.\n  issuance: Created per workspace in API access (https://app.tremi.ai/settings/api) by an organization administrator.\n  expiration: A null `access_key.expires_at` on GET /api/public/v1/organization/ means no scheduled expiration.\n  rotation: Rotating the secret on an existing API key preserves its identity and idempotency replay scope.\n  storage: Keys are stored as a hash server-side\
  \ (https://www.tremi.ai/security); keep keys on trusted servers.\n  sources:\n  - openapi/wattson-health-tremi-automation-openapi.yml\n  - https://app.tremi.ai/api/public/v1/guides/first-request/\n  - https://app.tremi.ai/api/public/v1/guides/errors-and-retries/\nkey_scopes:\n  note: Not OAuth. Each organization key carries one of three cumulative access scopes; the contract marks every operation with x-required-scope (read 16 ops, read_run 15, read_run_create 36).\n  extension: x-required-scope\n  scopes:\n  - name: read\n    label: Read\n    description: Covers organization details and read-only automation, run and communication work.\n  - name: read_run\n    label: Read/Run\n    description: Adds run submission, run and group metadata changes, controls and review.\n  - name: read_run_create\n    label: Read/Run/Create\n    description: Adds automation authoring, publication, provider connections and capability configuration.\nmcp:\n  endpoint: https://app.tremi.ai/mcp\n  auth: The same\
  \ organization API key in the Authorization Bearer header on every request; tools/list advertises only tools the key can call.\n  docs: https://app.tremi.ai/api/public/v1/guides/mcp/\n"
source_yaml_url: https://artifacts.apis.io/wattson-health/authentication/wattson-health-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Healthcare
- Patient Engagement
- Pharmacy
- Automation
- AI Voice
- SMS
- Y Combinator
---
