---
anonymous_access: true
api_key_in: []
api_specs:
- filename: ml-nightworx-io-health-api-openapi.yml
  format: yaml
  label: CUBBY HOUSE by ML-NIGHTWORX Health API
  slug: ml-nightworx-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ml-nightworx-io/openapi/ml-nightworx-io-health-api-openapi.yml
- filename: ml-nightworx-io-products-api-openapi.yml
  format: yaml
  label: CUBBY HOUSE by ML-NIGHTWORX Products API
  slug: ml-nightworx-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ml-nightworx-io/openapi/ml-nightworx-io-products-api-openapi.yml
- filename: ml-nightworx-io-products-jsonld-api-openapi.yml
  format: yaml
  label: CUBBY HOUSE by ML-NIGHTWORX Products.jsonld API
  slug: ml-nightworx-io-products-jsonld-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ml-nightworx-io/openapi/ml-nightworx-io-products-jsonld-api-openapi.yml
- filename: ml-nightworx-io-retailers-api-openapi.yml
  format: yaml
  label: CUBBY HOUSE by ML-NIGHTWORX Retailers API
  slug: ml-nightworx-io-retailers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ml-nightworx-io/openapi/ml-nightworx-io-retailers-api-openapi.yml
- filename: ml-nightworx-io-search-api-openapi.yml
  format: yaml
  label: CUBBY HOUSE by ML-NIGHTWORX Search API
  slug: ml-nightworx-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ml-nightworx-io/openapi/ml-nightworx-io-search-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: CUBBY HOUSE by ML-NIGHTWORX Authentication
name_suffix: Authentication
oauth_flows: []
overview: CUBBY HOUSE by ML-NIGHTWORX declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: CUBBY HOUSE by ML-NIGHTWORX
provider_slug: ml-nightworx-io
scheme_count: 2
schemes:
- description: No authentication required. The free tier needs no API key ("FREE  No API key required"); the OpenAPI declares no securitySchemes.
  type: none
- description: Beyond the free tier, requests return HTTP 402 Payment Required and are retried with an X-Payment header carrying a base64 signed USDC transfer on Base (x402 protocol). This is payment, not identity; the response carries X-Payment-Response.
  in: header
  name: X-Payment
  type: x402
slug: ml-nightworx-io-authentication
source_filename: ml-nightworx-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: CUBBY HOUSE (DOME) authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://dome.ml-nightworx.io/developers\ndocs: https://dome.ml-nightworx.io/developers\nschemes:\n- type: none\n  description: \"No authentication required. The free tier needs no API key (\\\"FREE  No API key required\\\"); the OpenAPI declares no securitySchemes.\"\n- type: x402\n  in: header\n  name: X-Payment\n  description: Beyond the free tier, requests return HTTP 402 Payment Required and are retried with an X-Payment header carrying a base64 signed USDC transfer on Base (x402 protocol). This is payment, not identity; the response carries X-Payment-Response.\n"
source_yaml_url: https://artifacts.apis.io/ml-nightworx-io/authentication/ml-nightworx-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Mattresses
- E-Commerce
- Product Comparison
- Artificial Intelligence
- AI Agents
- Retail
- Australia
- Sleep
---
