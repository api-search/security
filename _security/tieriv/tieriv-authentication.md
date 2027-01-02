---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tieriv-fms-map-api-api-openapi.yml
  format: yaml
  label: TIER IV FMS Map API
  slug: tieriv-fms-map-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tieriv/openapi/tieriv-fms-map-api-api-openapi.yml
- filename: tieriv-fms-project-api-api-openapi.yml
  format: yaml
  label: TIER IV FMS Project API
  slug: tieriv-fms-project-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tieriv/openapi/tieriv-fms-project-api-api-openapi.yml
- filename: tieriv-fms-schedule-api-api-openapi.yml
  format: yaml
  label: TIER IV FMS Schedule API
  slug: tieriv-fms-schedule-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tieriv/openapi/tieriv-fms-schedule-api-api-openapi.yml
- filename: tieriv-fms-vehicle-api-api-openapi.yml
  format: yaml
  label: TIER IV FMS Vehicle API
  slug: tieriv-fms-vehicle-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tieriv/openapi/tieriv-fms-vehicle-api-api-openapi.yml
- filename: tieriv-fms-websocket-api-api-openapi.yml
  format: yaml
  label: TIER IV FMS WebSocket API
  slug: tieriv-fms-websocket-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tieriv/openapi/tieriv-fms-websocket-api-api-openapi.yml
auth_types: []
description: Web.Auto Auth は、 Web.Auto の様々なサービスや、API にアクセスするためのアクセストークンを発行する認可サーバーです。
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TIER IV Authentication
name_suffix: Authentication
oauth_flows: []
overview: TIER IV declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: TIER IV
provider_slug: tieriv
scheme_count: 1
schemes:
- evidence: Web.Auto Auth に、アクセストークンをリクエストします (OAuth2.0 Client Credentials Flow)。
  flows:
  - client_credentials
  how_to_obtain: システムアカウントを発行し、OAuth2.0 Client Credentials Flow を使用してアクセストークンを取得します。
  name: Web.Auto Auth
  type: oauth2
slug: tieriv-authentication
source_filename: tieriv-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.web.auto/developers-guides/auth/introduction
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.web.auto/developers-guides/auth/introduction\nsources:\n- https://docs.web.auto/developers-guides/auth/introduction\n- https://docs.web.auto/user-manuals/tier-iv-account/quick-start/\ndescription: Web.Auto Auth は、 Web.Auto の様々なサービスや、API にアクセスするためのアクセストークンを発行する認可サーバーです。\nschemes:\n- type: oauth2\n  name: Web.Auto Auth\n  evidence: Web.Auto Auth に、アクセストークンをリクエストします (OAuth2.0 Client Credentials Flow)。\n  flows:\n  - client_credentials\n  how_to_obtain: システムアカウントを発行し、OAuth2.0 Client Credentials Flow を使用してアクセストークンを取得します。\ndocs: https://docs.web.auto/developers-guides/auth/introduction\n"
source_yaml_url: https://artifacts.apis.io/tieriv/authentication/tieriv-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Autonomous Driving
- Automotive
- Mobility
- Open Source
- Autoware
- Robotics
- Japan
---
