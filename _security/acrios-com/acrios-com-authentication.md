---
anonymous_access: false
api_key_in: []
api_specs:
- filename: acrios-com-firmware-api-openapi.yml
  format: yaml
  label: ACRIOS Systems Firmware API
  slug: acrios-com-firmware-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrios-com/openapi/acrios-com-firmware-api-openapi.yml
- filename: acrios-com-groups-api-openapi.yml
  format: yaml
  label: ACRIOS Systems Groups API
  slug: acrios-com-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrios-com/openapi/acrios-com-groups-api-openapi.yml
- filename: acrios-com-lua-api-openapi.yml
  format: yaml
  label: ACRIOS Systems Lua API
  slug: acrios-com-lua-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrios-com/openapi/acrios-com-lua-api-openapi.yml
- filename: acrios-com-meters-api-openapi.yml
  format: yaml
  label: ACRIOS Systems Meters API
  slug: acrios-com-meters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrios-com/openapi/acrios-com-meters-api-openapi.yml
- filename: acrios-com-other-api-openapi.yml
  format: yaml
  label: ACRIOS Systems Other API
  slug: acrios-com-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrios-com/openapi/acrios-com-other-api-openapi.yml
- filename: acrios-com-others-api-openapi.yml
  format: yaml
  label: ACRIOS Systems Others API
  slug: acrios-com-others-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrios-com/openapi/acrios-com-others-api-openapi.yml
- filename: acrios-com-parsers-api-openapi.yml
  format: yaml
  label: ACRIOS Systems Parsers API
  slug: acrios-com-parsers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrios-com/openapi/acrios-com-parsers-api-openapi.yml
- filename: acrios-com-units-api-openapi.yml
  format: yaml
  label: ACRIOS Systems Units API
  slug: acrios-com-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrios-com/openapi/acrios-com-units-api-openapi.yml
- filename: acrios-com-user-api-openapi.yml
  format: yaml
  label: ACRIOS Systems User API
  slug: acrios-com-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrios-com/openapi/acrios-com-user-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: ACRIOS Systems Authentication
name_suffix: Authentication
oauth_flows:
- password
overview: ACRIOS Systems secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the password flow(s).
provider_name: ACRIOS Systems
provider_slug: acrios-com
scheme_count: 1
schemes:
- flows:
  - flow: password
    scopes: 0
    tokenUrl: token
  name: OAuth2PasswordBearer
  sources:
  - openapi/acrios-com-wmbus-backend-api-openapi.yml
  type: oauth2
slug: acrios-com-authentication
source_filename: acrios-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: derived\nsource: openapi/acrios-com-wmbus-backend-api-openapi.yml\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - password\nschemes:\n- name: OAuth2PasswordBearer\n  type: oauth2\n  flows:\n  - flow: password\n    tokenUrl: token\n    scopes: 0\n  sources:\n  - openapi/acrios-com-wmbus-backend-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/acrios-com/authentication/acrios-com-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- IoT
- Smart Metering
- LoRaWAN
- NB-IoT
- M-Bus
- Utilities
- Hardware
---
