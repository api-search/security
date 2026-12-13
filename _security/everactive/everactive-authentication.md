---
anonymous_access: false
api_key_in: []
api_specs:
- filename: everactive-config-api-openapi.yml
  format: yaml
  label: Everactive Config API
  slug: everactive-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-config-api-openapi.yml
- filename: everactive-evergateways-api-openapi.yml
  format: yaml
  label: Everactive Evergateways API
  slug: everactive-evergateways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-evergateways-api-openapi.yml
- filename: everactive-eversensors-api-openapi.yml
  format: yaml
  label: Everactive Eversensors API
  slug: everactive-eversensors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-eversensors-api-openapi.yml
- filename: everactive-fulltime-waveform-api-openapi.yml
  format: yaml
  label: Everactive Fulltime Waveform API
  slug: everactive-fulltime-waveform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-fulltime-waveform-api-openapi.yml
- filename: everactive-gateways-api-openapi.yml
  format: yaml
  label: Everactive Gateways API
  slug: everactive-gateways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-gateways-api-openapi.yml
- filename: everactive-health-api-openapi.yml
  format: yaml
  label: Everactive Health API
  slug: everactive-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-health-api-openapi.yml
- filename: everactive-management-api-openapi.yml
  format: yaml
  label: Everactive Management API
  slug: everactive-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-management-api-openapi.yml
- filename: everactive-mqtt-api-openapi.yml
  format: yaml
  label: Everactive Mqtt API
  slug: everactive-mqtt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-mqtt-api-openapi.yml
- filename: everactive-network-api-openapi.yml
  format: yaml
  label: Everactive Network API
  slug: everactive-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-network-api-openapi.yml
- filename: everactive-sensors-api-openapi.yml
  format: yaml
  label: Everactive Sensors API
  slug: everactive-sensors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-sensors-api-openapi.yml
- filename: everactive-webhooks-api-openapi.yml
  format: yaml
  label: Everactive Webhooks API
  slug: everactive-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-webhooks-api-openapi.yml
auth_types: []
description: Authentication uses HTTP Basic authentication with Base64‑encoded credentials.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Everactive Authentication
name_suffix: Authentication
oauth_flows: []
overview: Everactive declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Everactive
provider_slug: everactive
scheme_count: 1
schemes:
- evidence: Credentials Basic base64
  header: Authorization
  location: header
  name: Basic
  type: http-basic
slug: everactive-authentication
source_filename: everactive-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.api.everactive.com/reference/get-gateways-serial-number-credentials
source_yaml: "generated: '2026-12-01'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.api.everactive.com/reference/get-gateways-serial-number-credentials\nsources:\n- https://docs.api.everactive.com/reference/get-gateways-serial-number-credentials\ndescription: Authentication uses HTTP Basic authentication with Base64‑encoded credentials.\nschemes:\n- type: http-basic\n  name: Basic\n  evidence: Credentials Basic base64\n  location: header\n  header: Authorization\nnote: No OAuth flows, API keys, or other schemes are documented on this page.\ndocs: https://docs.api.everactive.com/reference/get-gateways-serial-number-credentials\n"
source_yaml_url: https://artifacts.apis.io/everactive/authentication/everactive-authentication.yml
summary_line: 1 scheme
tags:
- Company
- IoT
- Sensors
- Energy Harvesting
- Ambient Computing
---
