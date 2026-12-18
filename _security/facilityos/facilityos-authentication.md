---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: facilityos-assethistory-api-openapi.yml
  format: yaml
  label: FacilityOS Asset History API
  slug: facilityos-assethistory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-assethistory-api-openapi.yml
- filename: facilityos-assets-api-openapi.yml
  format: yaml
  label: FacilityOS Assets API
  slug: facilityos-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-assets-api-openapi.yml
- filename: facilityos-keynius-api-openapi.yml
  format: yaml
  label: FacilityOS Keynius API
  slug: facilityos-keynius-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-keynius-api-openapi.yml
- filename: facilityos-log-api-openapi.yml
  format: yaml
  label: FacilityOS Log API
  slug: facilityos-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-log-api-openapi.yml
- filename: facilityos-loqit-api-openapi.yml
  format: yaml
  label: FacilityOS Lo Qit API
  slug: facilityos-loqit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-loqit-api-openapi.yml
- filename: facilityos-luxerone-api-openapi.yml
  format: yaml
  label: FacilityOS Luxer One API
  slug: facilityos-luxerone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-luxerone-api-openapi.yml
- filename: facilityos-mypup-api-openapi.yml
  format: yaml
  label: FacilityOS My Pup API
  slug: facilityos-mypup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-mypup-api-openapi.yml
- filename: facilityos-organization-api-openapi.yml
  format: yaml
  label: FacilityOS Organization API
  slug: facilityos-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-organization-api-openapi.yml
- filename: facilityos-preferences-api-openapi.yml
  format: yaml
  label: FacilityOS Preferences API
  slug: facilityos-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-preferences-api-openapi.yml
- filename: facilityos-profiles-api-openapi.yml
  format: yaml
  label: FacilityOS Profiles API
  slug: facilityos-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-profiles-api-openapi.yml
- filename: facilityos-quadientcr-api-openapi.yml
  format: yaml
  label: FacilityOS Quadient Cr API
  slug: facilityos-quadientcr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-quadientcr-api-openapi.yml
- filename: facilityos-recipients-api-openapi.yml
  format: yaml
  label: FacilityOS Recipients API
  slug: facilityos-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-recipients-api-openapi.yml
- filename: facilityos-reports-api-openapi.yml
  format: yaml
  label: FacilityOS Reports API
  slug: facilityos-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-reports-api-openapi.yml
- filename: facilityos-requests-api-openapi.yml
  format: yaml
  label: FacilityOS Requests API
  slug: facilityos-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-requests-api-openapi.yml
- filename: facilityos-statuses-api-openapi.yml
  format: yaml
  label: FacilityOS Statuses API
  slug: facilityos-statuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-statuses-api-openapi.yml
- filename: facilityos-tz-api-openapi.yml
  format: yaml
  label: FacilityOS TZ API
  slug: facilityos-tz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-tz-api-openapi.yml
- filename: facilityos-utilities-api-openapi.yml
  format: yaml
  label: FacilityOS Utilities API
  slug: facilityos-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-utilities-api-openapi.yml
- filename: facilityos-variables-api-openapi.yml
  format: yaml
  label: FacilityOS Variables API
  slug: facilityos-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-variables-api-openapi.yml
- filename: facilityos-cost-centers-api-openapi.yml
  format: yaml
  label: FacilityOS Cost Centers API
  slug: facilityos-cost-centers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-cost-centers-api-openapi.yml
- filename: facilityos-health-check-api-openapi.yml
  format: yaml
  label: FacilityOS Health Check API
  slug: facilityos-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-health-check-api-openapi.yml
- filename: facilityos-purchase-order-api-openapi.yml
  format: yaml
  label: FacilityOS Purchase Order API
  slug: facilityos-purchase-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-purchase-order-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: FacilityOS Authentication
name_suffix: Authentication
oauth_flows: []
overview: FacilityOS secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: FacilityOS
provider_slug: facilityos
scheme_count: 2
schemes:
- description: 'Using the Authorization header with the Bearer scheme. The help center examples send ''Authorization: Bearer <token>'' on every call.'
  in: header
  name: Bearer
  parameter: Authorization
  sources:
  - openapi/facilityos-logisticsos-intra-api-v1-openapi.yml
  - openapi/facilityos-logisticsos-intra-api-v2-openapi.yml
  type: apiKey
- description: 'Both LogisticsOS API help-center articles state "Authentication: OAuth" and "Format: JSON". The token endpoint, grant type and scopes are NOT published; the implementation table assigns "Provide API endpoint access details and credentials" to FacilityOS, so credentials and the base URL are issued per client during implementation. A separate help-center search result (Address Book / Microsoft AD DS integration) states "Contact FacilityOS support to receive your API credentials. Your API credentials include your client ID and client secret".'
  name: OAuth (documented)
  sources:
  - https://help.facilityos.com/hc/en-us/articles/54278762342555-API-Integration-for-Purchase-Order-Line-Item-Receiving-POLIR
  - https://help.facilityos.com/hc/en-us/articles/57530376349211-API-Management-of-Recipient-List
  - https://help.facilityos.com/hc/en-us/search?query=API
  type: oauth2
slug: facilityos-authentication
source_filename: facilityos-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://help.facilityos.com/hc/en-us/articles/54278762342555-API-Integration-for-Purchase-Order-Line-Item-Receiving-POLIR\ndocs: https://help.facilityos.com/hc/en-us/articles/57530376349211-API-Management-of-Recipient-List\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: Bearer\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: \"Using the Authorization header with the Bearer scheme. The help center examples send 'Authorization: Bearer <token>' on every call.\"\n  sources:\n  - openapi/facilityos-logisticsos-intra-api-v1-openapi.yml\n  - openapi/facilityos-logisticsos-intra-api-v2-openapi.yml\n- name: OAuth (documented)\n  type: oauth2\n  description: 'Both LogisticsOS API help-center articles state \"Authentication: OAuth\" and \"Format: JSON\". The token\n    endpoint, grant type and scopes are NOT published; the implementation table assigns \"Provide API endpoint\
  \ access\n    details and credentials\" to FacilityOS, so credentials and the base URL are issued per client during implementation.\n    A separate help-center search result (Address Book / Microsoft AD DS integration) states \"Contact FacilityOS support\n    to receive your API credentials. Your API credentials include your client ID and client secret\".'\n  sources:\n  - https://help.facilityos.com/hc/en-us/articles/54278762342555-API-Integration-for-Purchase-Order-Line-Item-Receiving-POLIR\n  - https://help.facilityos.com/hc/en-us/articles/57530376349211-API-Management-of-Recipient-List\n  - https://help.facilityos.com/hc/en-us/search?query=API\ncredential_issuance: provider-issued during implementation (no self-service signup documented)\nnote: The OpenAPI contract declares no securitySchemes; the Authorization header is modelled as a per-operation header parameter. No scopes are documented, so no scopes artifact was written.\n"
source_yaml_url: https://artifacts.apis.io/facilityos/authentication/facilityos-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Company
- Facility Management
- Visitor Management
- Contractor Management
- Emergency Management
- Workplace Safety
- Security
- Compliance
---
