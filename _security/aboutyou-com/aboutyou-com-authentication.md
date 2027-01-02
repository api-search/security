---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: aboutyou-com-brands-api-openapi.yml
  format: yaml
  label: ABOUT YOU Brands API
  slug: aboutyou-com-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutyou-com/openapi/aboutyou-com-brands-api-openapi.yml
- filename: aboutyou-com-categories-api-openapi.yml
  format: yaml
  label: ABOUT YOU Categories API
  slug: aboutyou-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutyou-com/openapi/aboutyou-com-categories-api-openapi.yml
- filename: aboutyou-com-countries-api-openapi.yml
  format: yaml
  label: ABOUT YOU Countries API
  slug: aboutyou-com-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutyou-com/openapi/aboutyou-com-countries-api-openapi.yml
- filename: aboutyou-com-orders-api-openapi.yml
  format: yaml
  label: ABOUT YOU Orders API
  slug: aboutyou-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutyou-com/openapi/aboutyou-com-orders-api-openapi.yml
- filename: aboutyou-com-products-api-openapi.yml
  format: yaml
  label: ABOUT YOU Products API
  slug: aboutyou-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutyou-com/openapi/aboutyou-com-products-api-openapi.yml
- filename: aboutyou-com-reports-api-openapi.yml
  format: yaml
  label: ABOUT YOU Reports API
  slug: aboutyou-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutyou-com/openapi/aboutyou-com-reports-api-openapi.yml
- filename: aboutyou-com-results-api-openapi.yml
  format: yaml
  label: ABOUT YOU Results API
  slug: aboutyou-com-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutyou-com/openapi/aboutyou-com-results-api-openapi.yml
- filename: aboutyou-com-webhooks-api-openapi.yml
  format: yaml
  label: ABOUT YOU Webhooks API
  slug: aboutyou-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutyou-com/openapi/aboutyou-com-webhooks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ABOUT YOU Authentication
name_suffix: Authentication
oauth_flows: []
overview: ABOUT YOU secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ABOUT YOU
provider_slug: aboutyou-com
scheme_count: 1
schemes:
- description: API key as `prefix.secret`. A key can carry allowed IP ranges. A request from outside every range gets 403. A key without ranges accepts any address.
  in: header
  name: APIKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/aboutyou-com-openapi.yml
  type: apiKey
slug: aboutyou-com-authentication
source_filename: aboutyou-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://docs.partner.aboutyou.com/api/getting-started/api-authentication\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: APIKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: API key as `prefix.secret`. A key can carry allowed IP ranges. A request from outside every range gets 403. A key without ranges accepts any address.\n  sources:\n  - openapi/aboutyou-com-openapi.yml\ndocs: https://docs.partner.aboutyou.com/api/getting-started/api-authentication\nnotes:\n- Only Admin users can generate API keys (Settings > API Keys > + Add); a key may carry an optional expiration date and is shown only once.\n- Sandbox environments have their own API key; the same host is used with the Sandbox API Key for sandbox data.\n"
source_yaml_url: https://artifacts.apis.io/aboutyou-com/authentication/aboutyou-com-authentication.yml
summary_line: apiKey · header APIKeyAuth · 1 scheme
tags:
- Fashion
- Accessories
- Kids Clothing
- Men's Clothing
- E-Commerce
- Marketplace
- Retail
- Sellers
- Orders
- Inventory
- Webhooks
---
