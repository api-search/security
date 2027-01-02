---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: weenat-authentication-api-openapi.yml
  format: yaml
  label: Weenat Authentication API
  slug: weenat-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weenat/openapi/weenat-authentication-api-openapi.yml
- filename: weenat-data-api-openapi.yml
  format: yaml
  label: Weenat Data API
  slug: weenat-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weenat/openapi/weenat-data-api-openapi.yml
- filename: weenat-device-api-openapi.yml
  format: yaml
  label: Weenat Device API
  slug: weenat-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weenat/openapi/weenat-device-api-openapi.yml
- filename: weenat-farm-api-openapi.yml
  format: yaml
  label: Weenat Farm API
  slug: weenat-farm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weenat/openapi/weenat-farm-api-openapi.yml
- filename: weenat-metadata-api-openapi.yml
  format: yaml
  label: Weenat Metadata API
  slug: weenat-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weenat/openapi/weenat-metadata-api-openapi.yml
- filename: weenat-network-api-openapi.yml
  format: yaml
  label: Weenat Network API
  slug: weenat-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weenat/openapi/weenat-network-api-openapi.yml
- filename: weenat-plot-api-openapi.yml
  format: yaml
  label: Weenat Plot API
  slug: weenat-plot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weenat/openapi/weenat-plot-api-openapi.yml
- filename: weenat-weather-data-api-openapi.yml
  format: yaml
  label: Weenat Weather Data API
  slug: weenat-weather-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weenat/openapi/weenat-weather-data-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Weenat Authentication
name_suffix: Authentication
oauth_flows: []
overview: Weenat secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Weenat
provider_slug: weenat
scheme_count: 2
schemes:
- api: Weenat Developers API V3
  description: User-level API key. Created in the Weenat app under Account management -> API ("Click Create a key, name it, and copy it somewhere safe — it won't be shown again."). Up to 20 API keys per user; rate limits are shared across all of a user's keys.
  format: 'Authorization: Weenat-Api-Key <your-api-key>'
  in: header
  key_management_url: https://app.weenat.com/me/api
  name: TokenAuthentication
  parameter: Authorization
  sources:
  - openapi/weenat-openapi.yml
  - https://dev.weenat.com/v3/
  type: apiKey
- api: Weenat Developers API V2
  description: Token-based authentication with required prefix "JWT" or "Bearer". The V2 spec documents obtaining a sliding JWT from existing Weenat account credentials (POST /api-token-auth/) and refreshing it (POST /api-token-refresh/). Not probed (credential endpoints).
  format: 'Authorization: JWT <token>'
  in: header
  name: JWTAuthentication
  parameter: Authorization
  sources:
  - openapi/weenat-v2-openapi.yml
  type: apiKey
slug: weenat-authentication
source_filename: weenat-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://dev.weenat.com/v3/\ndocs: https://dev.weenat.com/v3/#auth\nderived_from:\n- openapi/weenat-openapi.yml\n- openapi/weenat-v2-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: TokenAuthentication\n  api: Weenat Developers API V3\n  type: apiKey\n  in: header\n  parameter: Authorization\n  format: 'Authorization: Weenat-Api-Key <your-api-key>'\n  description: User-level API key. Created in the Weenat app under Account management -> API (\"Click Create a key, name it, and copy it somewhere safe — it won't be shown again.\"). Up to 20 API keys per user; rate limits are shared across all of a user's keys.\n  key_management_url: https://app.weenat.com/me/api\n  sources:\n  - openapi/weenat-openapi.yml\n  - https://dev.weenat.com/v3/\n- name: JWTAuthentication\n  api: Weenat Developers API V2\n  type: apiKey\n  in: header\n  parameter: Authorization\n  format: 'Authorization: JWT <token>'\n\
  \  description: Token-based authentication with required prefix \"JWT\" or \"Bearer\". The V2 spec documents obtaining a sliding JWT from existing Weenat account credentials (POST /api-token-auth/) and refreshing it (POST /api-token-refresh/). Not probed (credential endpoints).\n  sources:\n  - openapi/weenat-v2-openapi.yml\nauthorization_model: Visibility follows the user's farm role (owner, administrator, reader, agent, advisor) — \"Your role determines the same level of visibility whether you use the Weenat app or the API.\"\noauth2: false\n"
source_yaml_url: https://artifacts.apis.io/weenat/authentication/weenat-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Agriculture
- AgTech
- Weather
- Irrigation
- IoT
- Sensors
- Soil Moisture
---
