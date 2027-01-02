---
anonymous_access: false
api_key_in: []
api_specs:
- filename: evstationdata-com-changes-api-openapi.yml
  format: yaml
  label: EVStationData Changes API
  slug: evstationdata-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evstationdata-com/openapi/evstationdata-com-changes-api-openapi.yml
- filename: evstationdata-com-coverage-api-openapi.yml
  format: yaml
  label: EVStationData Coverage API
  slug: evstationdata-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evstationdata-com/openapi/evstationdata-com-coverage-api-openapi.yml
- filename: evstationdata-com-export-api-openapi.yml
  format: yaml
  label: EVStationData Export API
  slug: evstationdata-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evstationdata-com/openapi/evstationdata-com-export-api-openapi.yml
- filename: evstationdata-com-stations-api-openapi.yml
  format: yaml
  label: EVStationData Stations API
  slug: evstationdata-com-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evstationdata-com/openapi/evstationdata-com-stations-api-openapi.yml
- filename: evstationdata-com-status-api-openapi.yml
  format: yaml
  label: EVStationData Status API
  slug: evstationdata-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evstationdata-com/openapi/evstationdata-com-status-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: EVStationData Authentication
name_suffix: Authentication
oauth_flows: []
overview: EVStationData declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: EVStationData
provider_slug: evstationdata-com
scheme_count: 1
schemes:
- description: HTTP Bearer authentication. A single API key is issued per account at https://evstationdata.com/account and sent on every call except GET /v1/status, which the provider documents as unauthenticated. The provider instructs holders to keep the key server-side in an environment variable and never place it in client code or repositories.
  evidence:
  - https://evstationdata.com/docs
  - https://evstationdata.com/openapi.json
  format: 'Authorization: Bearer YOUR_KEY'
  header: Authorization
  in: header
  key_expiry: Does not expire.
  key_rotation: Replace the key on the account page; the old key stops at once, plan and usage carry over.
  obtain_key_at: https://evstationdata.com/account
  scheme: bearer
  server_only: true
  type: http
  unauthenticated_endpoints:
  - GET /v1/status
slug: evstationdata-com-authentication
source_filename: evstationdata-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: EVStationData authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://evstationdata.com/docs\ndocs: https://evstationdata.com/docs\nspec: https://evstationdata.com/openapi.json\nschemes:\n- type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer YOUR_KEY'\n  description: >-\n    HTTP Bearer authentication. A single API key is issued per account at\n    https://evstationdata.com/account and sent on every call except GET /v1/status,\n    which the provider documents as unauthenticated. The provider instructs holders\n    to keep the key server-side in an environment variable and never place it in\n    client code or repositories.\n  obtain_key_at: https://evstationdata.com/account\n  key_rotation: Replace the key on the account page; the old key stops at once, plan and usage carry over.\n  key_expiry: Does not expire.\n  unauthenticated_endpoints:\n  - GET /v1/status\n  server_only: true\n  evidence:\n  -\
  \ https://evstationdata.com/docs\n  - https://evstationdata.com/openapi.json\nnotes: >-\n  OpenAPI 3.1 declares one security scheme, bearerAuth (type http, scheme bearer).\n  No OAuth, no OpenID Connect, no mutual TLS; no refresh flow; no multiple keys per\n  account are documented. Errors on authentication failure use the error codes\n  key_missing, key_wrong and key_removed on HTTP 401, and key_paused on HTTP 403.\n"
source_yaml_url: https://artifacts.apis.io/evstationdata-com/authentication/evstationdata-com-authentication.yml
summary_line: 1 scheme
tags:
- Electric Vehicles
- EV Charging
- Charging Stations
- Mobility
- Transportation
- Geolocation
- Mapping
---
