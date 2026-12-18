---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: dimensionalos-activate-api-openapi.yml
  format: yaml
  label: Dimensional Activate API
  slug: dimensionalos-activate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dimensionalos/openapi/dimensionalos-activate-api-openapi.yml
- filename: dimensionalos-auth-api-openapi.yml
  format: yaml
  label: Dimensional Auth API
  slug: dimensionalos-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dimensionalos/openapi/dimensionalos-auth-api-openapi.yml
- filename: dimensionalos-compute-api-openapi.yml
  format: yaml
  label: Dimensional Compute API
  slug: dimensionalos-compute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dimensionalos/openapi/dimensionalos-compute-api-openapi.yml
- filename: dimensionalos-console-api-openapi.yml
  format: yaml
  label: Dimensional Console API
  slug: dimensionalos-console-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dimensionalos/openapi/dimensionalos-console-api-openapi.yml
- filename: dimensionalos-data-api-openapi.yml
  format: yaml
  label: Dimensional Data API
  slug: dimensionalos-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dimensionalos/openapi/dimensionalos-data-api-openapi.yml
- filename: dimensionalos-dimos-cloud-api-openapi.yml
  format: yaml
  label: Dimensional Dimos Cloud API
  slug: dimensionalos-dimos-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dimensionalos/openapi/dimensionalos-dimos-cloud-api-openapi.yml
- filename: dimensionalos-health-api-openapi.yml
  format: yaml
  label: Dimensional Health API
  slug: dimensionalos-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dimensionalos/openapi/dimensionalos-health-api-openapi.yml
- filename: dimensionalos-keys-api-openapi.yml
  format: yaml
  label: Dimensional Keys API
  slug: dimensionalos-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dimensionalos/openapi/dimensionalos-keys-api-openapi.yml
- filename: dimensionalos-portal-api-openapi.yml
  format: yaml
  label: Dimensional Portal API
  slug: dimensionalos-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dimensionalos/openapi/dimensionalos-portal-api-openapi.yml
- filename: dimensionalos-session-api-openapi.yml
  format: yaml
  label: Dimensional Session API
  slug: dimensionalos-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dimensionalos/openapi/dimensionalos-session-api-openapi.yml
- filename: dimensionalos-sessions-api-openapi.yml
  format: yaml
  label: Dimensional Sessions API
  slug: dimensionalos-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dimensionalos/openapi/dimensionalos-sessions-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Dimensional Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dimensional secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Dimensional
provider_slug: dimensionalos
scheme_count: 2
schemes:
- name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/dimensionalos-openapi.yml
  type: http
- in: header
  name: APIKeyHeader
  parameter: X-Robot-API-Key
  sources:
  - openapi/dimensionalos-openapi.yml
  type: apiKey
slug: dimensionalos-authentication
source_filename: dimensionalos-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: openapi/dimensionalos-openapi.yml\ndocs: https://docs.dimensional.org/capabilities/teleoperation/hosted.md\ndocs_also:\n- https://docs.dimensional.org/usage/cloud_data.md\n- https://docs.dimensional.org/usage/cli.md\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/dimensionalos-openapi.yml\n- name: APIKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-Robot-API-Key\n  sources:\n  - openapi/dimensionalos-openapi.yml\nkey_format:\n  prefix: dimos_sk_\n  evidence: 'hosted teleop docs example: `--transports.broker.api-key=dimos_sk_...`'\nkey_management:\n  console: https://console.dimensional.org/console/keys\n  text: Sign in to the Dimensional console; under API keys click Create key; copy the key (shown once).\n  scope: '\"The API key alone is enough; one key drives the CLI, uploads, and teleop.\"'\ninteractive_login:\
  \ '`dimos login` — device-code sign-in for the hosted platform; the key lands in the system keyring or ~/.config/dimos/credentials. `dimos logout` and `dimos whoami` manage the stored key.'\nnon_interactive:\n  env_vars:\n  - DIMOS_CLOUD_API_KEY\n  - TRANSPORTS__BROKER__API_KEY\n  text: '`api_key` overrides the stored `dimos login` credential (`DIMOS_CLOUD_API_KEY` for CI).'\n"
source_yaml_url: https://artifacts.apis.io/dimensionalos/authentication/dimensionalos-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Robotics
- Open Source
- Operating Systems
- Artificial Intelligence
- Agents
- Python
---
