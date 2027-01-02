---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: travelkit-dev-airwallex-issuing-api-api-openapi.yml
  format: yaml
  label: TravelKit Airwallex Issuing API
  slug: travelkit-dev-airwallex-issuing-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-airwallex-issuing-api-api-openapi.yml
- filename: travelkit-dev-apaleo-pms-api-api-openapi.yml
  format: yaml
  label: TravelKit Apaleo PMS API
  slug: travelkit-dev-apaleo-pms-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-apaleo-pms-api-api-openapi.yml
- filename: travelkit-dev-avis-budget-group-cars-api-api-openapi.yml
  format: yaml
  label: TravelKit Avis Budget Group Cars API
  slug: travelkit-dev-avis-budget-group-cars-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-avis-budget-group-cars-api-api-openapi.yml
- filename: travelkit-dev-booking-com-demand-api-api-openapi.yml
  format: yaml
  label: TravelKit Booking.com Demand API
  slug: travelkit-dev-booking-com-demand-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-booking-com-demand-api-api-openapi.yml
- filename: travelkit-dev-catalog-api-openapi.yml
  format: yaml
  label: TravelKit Catalog API
  slug: travelkit-dev-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-catalog-api-openapi.yml
- filename: travelkit-dev-duffel-air-api-api-openapi.yml
  format: yaml
  label: TravelKit Duffel Air API
  slug: travelkit-dev-duffel-air-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-duffel-air-api-api-openapi.yml
- filename: travelkit-dev-expedia-group-rapid-api-api-openapi.yml
  format: yaml
  label: TravelKit Expedia Group Rapid API
  slug: travelkit-dev-expedia-group-rapid-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-expedia-group-rapid-api-api-openapi.yml
- filename: travelkit-dev-getyourguide-partner-api-api-openapi.yml
  format: yaml
  label: TravelKit GetYourGuide Partner API
  slug: travelkit-dev-getyourguide-partner-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-getyourguide-partner-api-api-openapi.yml
- filename: travelkit-dev-hotelbeds-hotel-api-api-openapi.yml
  format: yaml
  label: TravelKit Hotelbeds Hotel API
  slug: travelkit-dev-hotelbeds-hotel-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-hotelbeds-hotel-api-api-openapi.yml
- filename: travelkit-dev-platform-discovery-api-openapi.yml
  format: yaml
  label: TravelKit Platform Discovery API
  slug: travelkit-dev-platform-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-platform-discovery-api-openapi.yml
- filename: travelkit-dev-rail-europe-era-api-api-openapi.yml
  format: yaml
  label: TravelKit Rail Europe ERA API
  slug: travelkit-dev-rail-europe-era-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-rail-europe-era-api-api-openapi.yml
- filename: travelkit-dev-records-api-openapi.yml
  format: yaml
  label: TravelKit Records API
  slug: travelkit-dev-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-records-api-openapi.yml
- filename: travelkit-dev-schemas-api-openapi.yml
  format: yaml
  label: TravelKit Schemas API
  slug: travelkit-dev-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-schemas-api-openapi.yml
- filename: travelkit-dev-webhooks-api-openapi.yml
  format: yaml
  label: TravelKit Webhooks API
  slug: travelkit-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 9
method: searched
name: TravelKit Authentication
name_suffix: Authentication
oauth_flows: []
overview: TravelKit secures its APIs with apiKey and http across 9 declared security schemes, as derived from its OpenAPI definitions.
provider_name: TravelKit
provider_slug: travelkit-dev
scheme_count: 9
schemes:
- description: 'EAN apikey=tk_demo_key,signature=SHA512(apiKey+secret+timestamp),timestamp=<UNIX_SEC> (secret: tk_demo_secret)'
  in: header
  name: ExpediaEanSignature
  parameter: Authorization
  sources:
  - openapi/travelkit-dev-mock-platform-openapi.yml
  type: apiKey
- description: 'Demo token: duffel_test_tk_demo'
  name: DuffelBearer
  scheme: bearer
  sources:
  - openapi/travelkit-dev-mock-platform-openapi.yml
  type: http
- description: 'Required header value: v2'
  in: header
  name: DuffelVersion
  parameter: Duffel-Version
  sources:
  - openapi/travelkit-dev-mock-platform-openapi.yml
  type: apiKey
- description: 'Demo key: tk_hb_demo_key'
  in: header
  name: HotelbedsApiKey
  parameter: Api-key
  sources:
  - openapi/travelkit-dev-mock-platform-openapi.yml
  type: apiKey
- description: 'SHA256(apiKey + secret + unixTimestampSeconds) (demo secret: tk_hb_demo_secret)'
  in: header
  name: HotelbedsSignature
  parameter: X-Signature
  sources:
  - openapi/travelkit-dev-mock-platform-openapi.yml
  type: apiKey
- description: 'Numeric demo affiliate ID: 123456'
  in: header
  name: BookingAffiliateId
  parameter: X-Affiliate-Id
  sources:
  - openapi/travelkit-dev-mock-platform-openapi.yml
  type: apiKey
- description: 'Demo token: tk_gyg_demo_token'
  in: header
  name: GetYourGuideToken
  parameter: X-Access-Token
  sources:
  - openapi/travelkit-dev-mock-platform-openapi.yml
  type: apiKey
- description: 'Demo point of sale: tk_pos_demo'
  in: header
  name: RailEuropePos
  parameter: X-Point-Of-Sale
  sources:
  - openapi/travelkit-dev-mock-platform-openapi.yml
  type: apiKey
- description: 'Demo client ID: tk_abg_demo_client'
  in: header
  name: AvisBudgetClientId
  parameter: client_id
  sources:
  - openapi/travelkit-dev-mock-platform-openapi.yml
  type: apiKey
slug: travelkit-dev-authentication
source_filename: travelkit-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: openapi/travelkit-dev-mock-platform-openapi.yml securitySchemes; https://travelkit.dev/mock; https://travelkit.dev/docs/catalog-api; https://mcp.travelkit.dev/\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ExpediaEanSignature\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'EAN apikey=tk_demo_key,signature=SHA512(apiKey+secret+timestamp),timestamp=<UNIX_SEC> (secret: tk_demo_secret)'\n  sources:\n  - openapi/travelkit-dev-mock-platform-openapi.yml\n- name: DuffelBearer\n  type: http\n  scheme: bearer\n  description: 'Demo token: duffel_test_tk_demo'\n  sources:\n  - openapi/travelkit-dev-mock-platform-openapi.yml\n- name: DuffelVersion\n  type: apiKey\n  in: header\n  parameter: Duffel-Version\n  description: 'Required header value: v2'\n  sources:\n  - openapi/travelkit-dev-mock-platform-openapi.yml\n- name: HotelbedsApiKey\n  type: apiKey\n  in: header\n\
  \  parameter: Api-key\n  description: 'Demo key: tk_hb_demo_key'\n  sources:\n  - openapi/travelkit-dev-mock-platform-openapi.yml\n- name: HotelbedsSignature\n  type: apiKey\n  in: header\n  parameter: X-Signature\n  description: 'SHA256(apiKey + secret + unixTimestampSeconds) (demo secret: tk_hb_demo_secret)'\n  sources:\n  - openapi/travelkit-dev-mock-platform-openapi.yml\n- name: BookingAffiliateId\n  type: apiKey\n  in: header\n  parameter: X-Affiliate-Id\n  description: 'Numeric demo affiliate ID: 123456'\n  sources:\n  - openapi/travelkit-dev-mock-platform-openapi.yml\n- name: GetYourGuideToken\n  type: apiKey\n  in: header\n  parameter: X-Access-Token\n  description: 'Demo token: tk_gyg_demo_token'\n  sources:\n  - openapi/travelkit-dev-mock-platform-openapi.yml\n- name: RailEuropePos\n  type: apiKey\n  in: header\n  parameter: X-Point-Of-Sale\n  description: 'Demo point of sale: tk_pos_demo'\n  sources:\n  - openapi/travelkit-dev-mock-platform-openapi.yml\n- name: AvisBudgetClientId\n\
  \  type: apiKey\n  in: header\n  parameter: client_id\n  description: 'Demo client ID: tk_abg_demo_client'\n  sources:\n  - openapi/travelkit-dev-mock-platform-openapi.yml\ndocs: https://travelkit.dev/mock\nnote: 'TravelKit''s own Catalog API (static files) and remote MCP (auth: none) need no credentials. Every scheme listed here belongs to the mock platform and imitates the named third-party provider''s auth (EAN SHA-512 signature, Bearer, Api-key + X-Signature, OAuth2 client credentials) using published demo credentials only; strict mode refuses non-demo keys and X-TravelKit-Auth-Mode: permissive relaxes the checks. Never send real provider credentials.'\nkeyless_surfaces:\n- api: TravelKit Catalog API\n  auth: none\n- api: TravelKit Remote MCP\n  auth: none\n"
source_yaml_url: https://artifacts.apis.io/travelkit-dev/authentication/travelkit-dev-authentication.yml
summary_line: apiKey/http · 9 schemes
tags:
- Company
- Travel
- MCP
- AI Agents
- Agent Skills
- API Catalog
- Sandbox
- Airports
- Open Source
---
