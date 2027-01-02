---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: ubiquiti-devices-api-openapi.yml
  format: yaml
  label: Ubiquiti Devices API
  slug: ubiquiti-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-devices-api-openapi.yml
- filename: ubiquiti-hosts-api-openapi.yml
  format: yaml
  label: Ubiquiti Hosts API
  slug: ubiquiti-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-hosts-api-openapi.yml
- filename: ubiquiti-isp-metrics-api-openapi.yml
  format: yaml
  label: Ubiquiti ISP Metrics API
  slug: ubiquiti-isp-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-isp-metrics-api-openapi.yml
- filename: ubiquiti-sd-wan-api-openapi.yml
  format: yaml
  label: Ubiquiti SD-WAN API
  slug: ubiquiti-sd-wan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-sd-wan-api-openapi.yml
- filename: ubiquiti-sites-api-openapi.yml
  format: yaml
  label: Ubiquiti Sites API
  slug: ubiquiti-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-sites-api-openapi.yml
- filename: ubiquiti-access-points-api-openapi.yml
  format: yaml
  label: Ubiquiti Access Points API
  slug: ubiquiti-access-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-access-points-api-openapi.yml
- filename: ubiquiti-assets-api-openapi.yml
  format: yaml
  label: Ubiquiti Assets API
  slug: ubiquiti-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-assets-api-openapi.yml
- filename: ubiquiti-floor-plans-api-openapi.yml
  format: yaml
  label: Ubiquiti Floor Plans API
  slug: ubiquiti-floor-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-floor-plans-api-openapi.yml
- filename: ubiquiti-inventory-api-openapi.yml
  format: yaml
  label: Ubiquiti Inventory API
  slug: ubiquiti-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-inventory-api-openapi.yml
- filename: ubiquiti-project-api-openapi.yml
  format: yaml
  label: Ubiquiti Project API
  slug: ubiquiti-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-project-api-openapi.yml
- filename: ubiquiti-switches-api-openapi.yml
  format: yaml
  label: Ubiquiti Switches API
  slug: ubiquiti-switches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-switches-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Ubiquiti Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ubiquiti secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Ubiquiti
provider_slug: ubiquiti
scheme_count: 1
schemes:
- description: API key generated at https://unifi.ui.com/settings/api-keys
  in: header
  name: ApiKeyAuth
  parameter: X-API-KEY
  sources:
  - openapi/ubiquiti-unifi-site-manager-api-openapi.yml
  type: apiKey
slug: ubiquiti-authentication
source_filename: ubiquiti-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/ubiquiti-unifi-site-manager-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-KEY\n  description: API key generated at https://unifi.ui.com/settings/api-keys\n  sources:\n  - openapi/ubiquiti-unifi-site-manager-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/ubiquiti/authentication/ubiquiti-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Networking
- Wi-Fi
- Switching
- Routing
- Surveillance
- Access Control
- ISP
- WISP
- UniFi
- UISP
- Ampli FI
---
