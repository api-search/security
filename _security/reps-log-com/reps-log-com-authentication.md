---
anonymous_access: false
api_key_in: []
api_specs:
- filename: reps-log-com-breakdown-api-openapi.yml
  format: yaml
  label: REPSLog Breakdown API
  slug: reps-log-com-breakdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-breakdown-api-openapi.yml
- filename: reps-log-com-categories-api-openapi.yml
  format: yaml
  label: REPSLog Categories API
  slug: reps-log-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-categories-api-openapi.yml
- filename: reps-log-com-dashboard-api-openapi.yml
  format: yaml
  label: REPSLog Dashboard API
  slug: reps-log-com-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-dashboard-api-openapi.yml
- filename: reps-log-com-goal-progress-api-openapi.yml
  format: yaml
  label: REPSLog Goal Progress API
  slug: reps-log-com-goal-progress-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-goal-progress-api-openapi.yml
- filename: reps-log-com-hours-summary-api-openapi.yml
  format: yaml
  label: REPSLog Hours Summary API
  slug: reps-log-com-hours-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-hours-summary-api-openapi.yml
- filename: reps-log-com-me-api-openapi.yml
  format: yaml
  label: REPSLog Me API
  slug: reps-log-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-me-api-openapi.yml
- filename: reps-log-com-participants-api-openapi.yml
  format: yaml
  label: REPSLog Participants API
  slug: reps-log-com-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-participants-api-openapi.yml
- filename: reps-log-com-properties-api-openapi.yml
  format: yaml
  label: REPSLog Properties API
  slug: reps-log-com-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-properties-api-openapi.yml
- filename: reps-log-com-stats-api-openapi.yml
  format: yaml
  label: REPSLog Stats API
  slug: reps-log-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-stats-api-openapi.yml
- filename: reps-log-com-time-logs-api-openapi.yml
  format: yaml
  label: REPSLog Time Logs API
  slug: reps-log-com-time-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-time-logs-api-openapi.yml
- filename: reps-log-com-user-settings-api-openapi.yml
  format: yaml
  label: REPSLog User Settings API
  slug: reps-log-com-user-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-user-settings-api-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: REPSLog Authentication
name_suffix: Authentication
oauth_flows: []
overview: REPSLog declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: REPSLog
provider_slug: reps-log-com
scheme_count: 1
schemes:
- evidence: Every request to /v1 must include your API key as a bearer token in the Authorization header.
  header: Authorization
  how_to_obtain: Create an API key in the Developer Portal; the key looks like rl_<keyId>.<secret>.
  location: header
  name: API key
  type: http-bearer
slug: reps-log-com-authentication
source_filename: reps-log-com-authentication.yml
source_heading: Authentication Profile
source_url: https://support.reps-log.com/hc/en-us/articles/52427785906067-Developer-Portal-API-keys
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://support.reps-log.com/hc/en-us/articles/52427785906067-Developer-Portal-API-keys\nsources:\n- https://support.reps-log.com/hc/en-us/articles/52427785906067-Developer-Portal-API-keys\n- https://support.reps-log.com/hc/en-us/articles/52428040796435-Developer-quickstart-API-reference\n- https://api.reps-log.com/docs/developer-quickstart.md\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: API key\n  evidence: Every request to /v1 must include your API key as a bearer token in the Authorization header.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the Developer Portal; the key looks like rl_<keyId>.<secret>.\ndocs: https://support.reps-log.com/hc/en-us/articles/52427785906067-Developer-Portal-API-keys\n"
source_yaml_url: https://artifacts.apis.io/reps-log-com/authentication/reps-log-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Real Estate
- Tax Compliance
- Time Tracking
---
