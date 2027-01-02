---
anonymous_access: false
api_key_in: []
api_specs:
- filename: surebright-order-api-openapi.yml
  format: yaml
  label: SureBright Order API
  slug: surebright-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surebright/openapi/surebright-order-api-openapi.yml
- filename: surebright-orders-api-openapi.yml
  format: yaml
  label: SureBright Orders API
  slug: surebright-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surebright/openapi/surebright-orders-api-openapi.yml
- filename: surebright-quotes-api-openapi.yml
  format: yaml
  label: SureBright Quotes API
  slug: surebright-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surebright/openapi/surebright-quotes-api-openapi.yml
- filename: surebright-storecategory-api-openapi.yml
  format: yaml
  label: SureBright Store Category API
  slug: surebright-storecategory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surebright/openapi/surebright-storecategory-api-openapi.yml
auth_types: []
description: Authentication schemes for SureBright API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SureBright Authentication
name_suffix: Authentication
oauth_flows: []
overview: SureBright declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SureBright
provider_slug: surebright
scheme_count: 1
schemes:
- evidence: They accept a merchant API key in the `X-SureBright-Access-Token` request header.
  header: X-SureBright-Access-Token
  how_to_obtain: Self‑serve in the SureBright Merchant Portal Developers page.
  location: header
  name: SureBright API Key
  type: apiKey
slug: surebright-authentication
source_filename: surebright-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.surebright.com/api-reference/authentication.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.surebright.com/api-reference/authentication.md\nsources:\n- https://docs.surebright.com/api-reference/authentication.md\n- https://docs.surebright.com/merchant-portal/developers.md\n- https://docs.surebright.com/api-reference/quickstart.md\n- https://docs.surebright.com/abandoned-cart-guide/klaviyo-setup.md\ndescription: Authentication schemes for SureBright API\nschemes:\n- type: apiKey\n  name: SureBright API Key\n  evidence: They accept a merchant API key in the `X-SureBright-Access-Token` request header.\n  location: header\n  header: X-SureBright-Access-Token\n  how_to_obtain: Self‑serve in the SureBright Merchant Portal Developers page.\ndocs: https://docs.surebright.com/api-reference/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/surebright/authentication/surebright-authentication.yml
summary_line: 1 scheme
tags:
- Warranty
- Product Protection
- Extended Warranty
- Shipping Protection
- E-Commerce
- Point-of-Sale
- Insurance
- MCP
---
