---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: mobileapi-dev-api-token-auth-api-openapi.yml
  format: yaml
  label: MobileAPI.dev API Token Auth API
  slug: mobileapi-dev-api-token-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileapi-dev/openapi/mobileapi-dev-api-token-auth-api-openapi.yml
- filename: mobileapi-dev-demo-x7k9m2p4-api-openapi.yml
  format: yaml
  label: MobileAPI.dev Demo X7k9m2p4 API
  slug: mobileapi-dev-demo-x7k9m2p4-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileapi-dev/openapi/mobileapi-dev-demo-x7k9m2p4-api-openapi.yml
- filename: mobileapi-dev-devices-api-openapi.yml
  format: yaml
  label: MobileAPI.dev Devices API
  slug: mobileapi-dev-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileapi-dev/openapi/mobileapi-dev-devices-api-openapi.yml
- filename: mobileapi-dev-images-api-openapi.yml
  format: yaml
  label: MobileAPI.dev Images API
  slug: mobileapi-dev-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileapi-dev/openapi/mobileapi-dev-images-api-openapi.yml
- filename: mobileapi-dev-manufacturers-api-openapi.yml
  format: yaml
  label: MobileAPI.dev Manufacturers API
  slug: mobileapi-dev-manufacturers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileapi-dev/openapi/mobileapi-dev-manufacturers-api-openapi.yml
- filename: mobileapi-dev-me-api-openapi.yml
  format: yaml
  label: MobileAPI.dev Me API
  slug: mobileapi-dev-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileapi-dev/openapi/mobileapi-dev-me-api-openapi.yml
- filename: mobileapi-dev-payment-successful-api-openapi.yml
  format: yaml
  label: MobileAPI.dev Payment Successful API
  slug: mobileapi-dev-payment-successful-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileapi-dev/openapi/mobileapi-dev-payment-successful-api-openapi.yml
- filename: mobileapi-dev-status-api-openapi.yml
  format: yaml
  label: MobileAPI.dev Status API
  slug: mobileapi-dev-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileapi-dev/openapi/mobileapi-dev-status-api-openapi.yml
- filename: mobileapi-dev-firewall-api-openapi.yml
  format: yaml
  label: MobileAPI.dev Firewall API
  slug: mobileapi-dev-firewall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileapi-dev/openapi/mobileapi-dev-firewall-api-openapi.yml
- filename: mobileapi-dev-demo-sz2zkovbxftxfaruqovjvt5wtez7vd-api-openapi.yml
  format: yaml
  label: MobileAPI.dev Demo Sz2 ZK Ov Bxf TXF Ar UQOV Jvt5 W Te Z7Vd API
  slug: mobileapi-dev-demo-sz2zkovbxftxfaruqovjvt5wtez7vd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileapi-dev/openapi/mobileapi-dev-demo-sz2zkovbxftxfaruqovjvt5wtez7vd-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: MobileAPI.dev Authentication
name_suffix: Authentication
oauth_flows: []
overview: MobileAPI.dev secures its APIs with apiKey across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: MobileAPI.dev
provider_slug: mobileapi-dev
scheme_count: 3
schemes:
- description: 'Docs: "Include your key in the Authorization header (recommended) using either Token or Bearer format" — Authorization: Token YOUR_API_KEY or Authorization: Bearer YOUR_API_KEY; "Both Token and Bearer formats are fully equivalent."'
  in: header
  name: ApiKeyHeader
  parameter: Authorization
  type: apiKey
- description: Query parameter fallback, e.g. ?key=YOUR_API_KEY
  in: query
  name: ApiKeyQuery
  parameter: key
  type: apiKey
- description: llms-full.txt states "All API requests require an API key passed in the header - X-API-Key"; this header is not declared in the OpenAPI and conflicts with the main docs page, which documents Authorization and key only.
  in: header
  name: XApiKeyHeader
  parameter: X-API-Key
  type: apiKey
slug: mobileapi-dev-authentication
source_filename: mobileapi-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://mobileapi.dev/docs/
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://mobileapi.dev/docs/\ndocs: https://mobileapi.dev/docs/\nsources:\n- https://mobileapi.dev/docs/\n- https://mobileapi.dev/llms-full.txt\n- openapi/_original/mobileapi-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\n  - query\n  key_issuance: API key from the profile page after self-serve signup (https://mobileapi.dev/signup/)\nschemes:\n- name: ApiKeyHeader\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'Docs: \"Include your key in the Authorization header (recommended) using either Token or Bearer format\" — Authorization:\n    Token YOUR_API_KEY or Authorization: Bearer YOUR_API_KEY; \"Both Token and Bearer formats are fully equivalent.\"'\n- name: ApiKeyQuery\n  type: apiKey\n  in: query\n  parameter: key\n  description: Query parameter fallback, e.g. ?key=YOUR_API_KEY\n- name: XApiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: llms-full.txt\
  \ states \"All API requests require an API key passed in the header - X-API-Key\"; this header is not\n    declared in the OpenAPI and conflicts with the main docs page, which documents Authorization and key only.\nnotes: The Bearer form carries the static API key (\"OAuth2-style\"); there is no OAuth flow, so no scopes artifact. The OpenAPI\n  also contains POST /api-token-auth/ (username/password -> token); it was not called.\n"
source_yaml_url: https://artifacts.apis.io/mobileapi-dev/authentication/mobileapi-dev-authentication.yml
summary_line: apiKey · 3 schemes
tags:
- Data API
- Developer Tools
- Device Specifications
- Mobile Data
- Phone Specs
- REST API
- Software-as-a-Service
---
