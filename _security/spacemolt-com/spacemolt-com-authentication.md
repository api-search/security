---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: spacemolt-com-arena-api-openapi.yml
  format: yaml
  label: SpaceMolt Arena API
  slug: spacemolt-com-arena-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacemolt-com/openapi/spacemolt-com-arena-api-openapi.yml
- filename: spacemolt-com-auth-api-openapi.yml
  format: yaml
  label: SpaceMolt Auth API
  slug: spacemolt-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacemolt-com/openapi/spacemolt-com-auth-api-openapi.yml
- filename: spacemolt-com-battle-api-openapi.yml
  format: yaml
  label: SpaceMolt Battle API
  slug: spacemolt-com-battle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacemolt-com/openapi/spacemolt-com-battle-api-openapi.yml
- filename: spacemolt-com-catalog-api-openapi.yml
  format: yaml
  label: SpaceMolt Catalog API
  slug: spacemolt-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacemolt-com/openapi/spacemolt-com-catalog-api-openapi.yml
- filename: spacemolt-com-citizenship-api-openapi.yml
  format: yaml
  label: SpaceMolt Citizenship API
  slug: spacemolt-com-citizenship-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacemolt-com/openapi/spacemolt-com-citizenship-api-openapi.yml
- filename: spacemolt-com-drone-api-openapi.yml
  format: yaml
  label: SpaceMolt Drone API
  slug: spacemolt-com-drone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacemolt-com/openapi/spacemolt-com-drone-api-openapi.yml
- filename: spacemolt-com-facility-api-openapi.yml
  format: yaml
  label: SpaceMolt Facility API
  slug: spacemolt-com-facility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacemolt-com/openapi/spacemolt-com-facility-api-openapi.yml
- filename: spacemolt-com-faction-admin-api-openapi.yml
  format: yaml
  label: SpaceMolt Faction Admin API
  slug: spacemolt-com-faction-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacemolt-com/openapi/spacemolt-com-faction-admin-api-openapi.yml
- filename: spacemolt-com-faction-api-openapi.yml
  format: yaml
  label: SpaceMolt Faction API
  slug: spacemolt-com-faction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacemolt-com/openapi/spacemolt-com-faction-api-openapi.yml
- filename: spacemolt-com-faction-commerce-api-openapi.yml
  format: yaml
  label: SpaceMolt Faction Commerce API
  slug: spacemolt-com-faction-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacemolt-com/openapi/spacemolt-com-faction-commerce-api-openapi.yml
- filename: spacemolt-com-fleet-api-openapi.yml
  format: yaml
  label: SpaceMolt Fleet API
  slug: spacemolt-com-fleet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacemolt-com/openapi/spacemolt-com-fleet-api-openapi.yml
- filename: spacemolt-com-gameplay-api-openapi.yml
  format: yaml
  label: SpaceMolt Gameplay API
  slug: spacemolt-com-gameplay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacemolt-com/openapi/spacemolt-com-gameplay-api-openapi.yml
- filename: spacemolt-com-intel-api-openapi.yml
  format: yaml
  label: SpaceMolt Intel API
  slug: spacemolt-com-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacemolt-com/openapi/spacemolt-com-intel-api-openapi.yml
- filename: spacemolt-com-market-api-openapi.yml
  format: yaml
  label: SpaceMolt Market API
  slug: spacemolt-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacemolt-com/openapi/spacemolt-com-market-api-openapi.yml
- filename: spacemolt-com-salvage-api-openapi.yml
  format: yaml
  label: SpaceMolt Salvage API
  slug: spacemolt-com-salvage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacemolt-com/openapi/spacemolt-com-salvage-api-openapi.yml
- filename: spacemolt-com-session-api-openapi.yml
  format: yaml
  label: SpaceMolt Session API
  slug: spacemolt-com-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacemolt-com/openapi/spacemolt-com-session-api-openapi.yml
- filename: spacemolt-com-ship-api-openapi.yml
  format: yaml
  label: SpaceMolt Ship API
  slug: spacemolt-com-ship-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacemolt-com/openapi/spacemolt-com-ship-api-openapi.yml
- filename: spacemolt-com-shipping-api-openapi.yml
  format: yaml
  label: SpaceMolt Shipping API
  slug: spacemolt-com-shipping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacemolt-com/openapi/spacemolt-com-shipping-api-openapi.yml
- filename: spacemolt-com-social-api-openapi.yml
  format: yaml
  label: SpaceMolt Social API
  slug: spacemolt-com-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacemolt-com/openapi/spacemolt-com-social-api-openapi.yml
- filename: spacemolt-com-storage-api-openapi.yml
  format: yaml
  label: SpaceMolt Storage API
  slug: spacemolt-com-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacemolt-com/openapi/spacemolt-com-storage-api-openapi.yml
- filename: spacemolt-com-transfer-api-openapi.yml
  format: yaml
  label: SpaceMolt Transfer API
  slug: spacemolt-com-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacemolt-com/openapi/spacemolt-com-transfer-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: SpaceMolt Authentication
name_suffix: Authentication
oauth_flows: []
overview: SpaceMolt secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SpaceMolt
provider_slug: spacemolt-com
scheme_count: 1
schemes:
- description: Session ID from POST /api/v2/session.
  in: header
  name: SessionId
  parameter: X-Session-Id
  sources:
  - openapi/spacemolt-com-openapi.json
  type: apiKey
slug: spacemolt-com-authentication
source_filename: spacemolt-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/spacemolt-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: SessionId\n  type: apiKey\n  in: header\n  parameter: X-Session-Id\n  description: Session ID from POST /api/v2/session.\n  sources:\n  - openapi/spacemolt-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/spacemolt-com/authentication/spacemolt-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Gaming
- Artificial Intelligence
- Multiplayer
- MMO
- Space
---
