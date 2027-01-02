---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: shipblu-cash-collections-api-openapi.yml
  format: yaml
  label: ShipBlu Cash Collections API
  slug: shipblu-cash-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-cash-collections-api-openapi.yml
- filename: shipblu-cities-api-openapi.yml
  format: yaml
  label: ShipBlu Cities API
  slug: shipblu-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-cities-api-openapi.yml
- filename: shipblu-delivery-orders-api-openapi.yml
  format: yaml
  label: ShipBlu Delivery Orders API
  slug: shipblu-delivery-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-delivery-orders-api-openapi.yml
- filename: shipblu-exchanges-api-openapi.yml
  format: yaml
  label: ShipBlu Exchanges API
  slug: shipblu-exchanges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-exchanges-api-openapi.yml
- filename: shipblu-governorates-api-openapi.yml
  format: yaml
  label: ShipBlu Governorates API
  slug: shipblu-governorates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-governorates-api-openapi.yml
- filename: shipblu-orders-api-openapi.yml
  format: yaml
  label: ShipBlu Orders API
  slug: shipblu-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-orders-api-openapi.yml
- filename: shipblu-pickup-points-api-openapi.yml
  format: yaml
  label: ShipBlu Pickup Points API
  slug: shipblu-pickup-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-pickup-points-api-openapi.yml
- filename: shipblu-pricing-api-openapi.yml
  format: yaml
  label: ShipBlu Pricing API
  slug: shipblu-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-pricing-api-openapi.yml
- filename: shipblu-return-points-api-openapi.yml
  format: yaml
  label: ShipBlu Return Points API
  slug: shipblu-return-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-return-points-api-openapi.yml
- filename: shipblu-returns-api-openapi.yml
  format: yaml
  label: ShipBlu Returns API
  slug: shipblu-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-returns-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ShipBlu Authentication
name_suffix: Authentication
oauth_flows: []
overview: ShipBlu secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ShipBlu
provider_slug: shipblu
scheme_count: 1
schemes:
- description: Send your API key in the Authorization header of every request, prefixed with Api-Key and a space. Each account has exactly one key, and it has full access to the account. Generate, regenerate or delete it in the merchant app under Settings -> Integrations -> API key. The scheme is named "Bearer" in the served Swagger document but the documented prefix is "Api-Key", not "Bearer".
  format: Api-Key <YOUR-API-KEY>
  in: header
  name: Bearer
  parameter: Authorization
  sources:
  - openapi/shipblu-openapi.yml
  - https://docs.shipblu.com/api-basics
  - https://docs.shipblu.com/quick-start
  type: apiKey
slug: shipblu-authentication
source_filename: shipblu-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.shipblu.com/api-basics\ndocs: https://docs.shipblu.com/api-basics#authentication\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: Bearer\n  type: apiKey\n  in: header\n  parameter: Authorization\n  format: 'Api-Key <YOUR-API-KEY>'\n  description: 'Send your API key in the Authorization header of every request, prefixed with Api-Key and a space. Each account has exactly one key, and it has full access to the account. Generate, regenerate or delete it in the merchant app under Settings -> Integrations -> API key. The scheme is named \"Bearer\" in the served Swagger document but the documented prefix is \"Api-Key\", not \"Bearer\".'\n  sources:\n  - openapi/shipblu-openapi.yml\n  - https://docs.shipblu.com/api-basics\n  - https://docs.shipblu.com/quick-start\nenvironments:\n- name: production\n  base_url: https://api.shipblu.com/api/v1\n- name: sandbox\n  base_url: https://api.staging.shipblu.com/api/v1\n\
  \  note: Keys from one environment do not work in the other.\nfailure_responses:\n- status: 401\n  meaning: The header is malformed, for example Api-Key with no key after it.\n- status: 403\n  meaning: 'The header is missing, the key is wrong or was regenerated, or your account cannot do this action (\"You do not have permission to perform this action.\").'\n- status: 403\n  meaning: Any POST, PATCH, PUT or DELETE while the account is on hold or inactive (read-only).\nscopes: none\nkey_rotation: Regenerate issues a new key and the old key stops working immediately.\n"
source_yaml_url: https://artifacts.apis.io/shipblu/authentication/shipblu-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Logistics
- Shipping
- Delivery
- E-Commerce
- Cash on Delivery
- Egypt
- Webhook
---
