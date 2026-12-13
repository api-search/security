---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: openchargemap-comment-api-openapi.yml
  format: yaml
  label: Open Charge Map Comment API
  slug: openchargemap-comment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-comment-api-openapi.yml
- filename: openchargemap-mediaitem-api-openapi.yml
  format: yaml
  label: Open Charge Map Mediaitem API
  slug: openchargemap-mediaitem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-mediaitem-api-openapi.yml
- filename: openchargemap-poi-api-openapi.yml
  format: yaml
  label: Open Charge Map Poi API
  slug: openchargemap-poi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-poi-api-openapi.yml
- filename: openchargemap-profile-api-openapi.yml
  format: yaml
  label: Open Charge Map Profile API
  slug: openchargemap-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-profile-api-openapi.yml
- filename: openchargemap-cdrs-controller-api-openapi.yml
  format: yaml
  label: Open Charge Map Cdrs Controller API
  slug: openchargemap-cdrs-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-cdrs-controller-api-openapi.yml
- filename: openchargemap-charging-profiles-controller-api-openapi.yml
  format: yaml
  label: Open Charge Map Charging Profiles Controller API
  slug: openchargemap-charging-profiles-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-charging-profiles-controller-api-openapi.yml
- filename: openchargemap-commands-controller-api-openapi.yml
  format: yaml
  label: Open Charge Map Commands Controller API
  slug: openchargemap-commands-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-commands-controller-api-openapi.yml
- filename: openchargemap-credentials-controller-api-openapi.yml
  format: yaml
  label: Open Charge Map Credentials Controller API
  slug: openchargemap-credentials-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-credentials-controller-api-openapi.yml
- filename: openchargemap-locations-controller-api-openapi.yml
  format: yaml
  label: Open Charge Map Locations Controller API
  slug: openchargemap-locations-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-locations-controller-api-openapi.yml
- filename: openchargemap-sessions-controller-api-openapi.yml
  format: yaml
  label: Open Charge Map Sessions Controller API
  slug: openchargemap-sessions-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-sessions-controller-api-openapi.yml
- filename: openchargemap-tariffs-controller-api-openapi.yml
  format: yaml
  label: Open Charge Map Tariffs Controller API
  slug: openchargemap-tariffs-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-tariffs-controller-api-openapi.yml
- filename: openchargemap-tokens-controller-api-openapi.yml
  format: yaml
  label: Open Charge Map Tokens Controller API
  slug: openchargemap-tokens-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-tokens-controller-api-openapi.yml
- filename: openchargemap-versions-controller-api-openapi.yml
  format: yaml
  label: Open Charge Map Versions Controller API
  slug: openchargemap-versions-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-versions-controller-api-openapi.yml
- filename: openchargemap-open-api-api-openapi.yml
  format: yaml
  label: Open Charge Map Open API
  slug: openchargemap-open-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-open-api-api-openapi.yml
- filename: openchargemap-reference-data-api-openapi.yml
  format: yaml
  label: Open Charge Map Reference Data API
  slug: openchargemap-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openchargemap/openapi/openchargemap-reference-data-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: Open Charge Map Authentication
name_suffix: Authentication
oauth_flows: []
overview: Open Charge Map secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Open Charge Map
provider_slug: openchargemap
scheme_count: 3
schemes:
- description: API Key supplied as query string parameter
  in: query
  name: APIKeyQueryString
  parameter: key
  sources:
  - openapi/openapi.yaml
  type: apiKey
- in: header
  name: APIKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/openapi.yaml
  type: apiKey
- name: UserAuthentication
  scheme: bearer
  sources:
  - openapi/openapi.yaml
  type: http
slug: openchargemap-authentication
source_filename: openchargemap-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/openapi.yaml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\n  - query\nschemes:\n- name: APIKeyQueryString\n  type: apiKey\n  in: query\n  parameter: key\n  description: API Key supplied as query string parameter\n  sources:\n  - openapi/openapi.yaml\n- name: APIKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/openapi.yaml\n- name: UserAuthentication\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/openchargemap/authentication/openchargemap-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Electric Vehicles
- EV Charging
- Charging Stations
- Points of Interest
- Open Data
- Geospatial
- Transportation
- Clean Energy
- Crowdsourced
- Registry
---
