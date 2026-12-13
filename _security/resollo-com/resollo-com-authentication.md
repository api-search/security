---
anonymous_access: false
api_key_in: []
api_specs:
- filename: resollo-com-orders-api-openapi.yml
  format: yaml
  label: Resollo Orders API
  slug: resollo-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resollo-com/openapi/resollo-com-orders-api-openapi.yml
- filename: resollo-com-products-api-openapi.yml
  format: yaml
  label: Resollo Products API
  slug: resollo-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resollo-com/openapi/resollo-com-products-api-openapi.yml
- filename: resollo-com-seller-status-api-openapi.yml
  format: yaml
  label: Resollo Seller Status API
  slug: resollo-com-seller-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resollo-com/openapi/resollo-com-seller-status-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Resollo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Resollo secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Resollo
provider_slug: resollo-com
scheme_count: 1
schemes:
- description: A per-user API key generated from the Resollo profile page ("AI Agent Access"). Identifies exactly one Resollo user; orders placed with it are attributed to that user.
  name: AgentApiKey
  scheme: bearer
  sources:
  - openapi/resollo-com-openapi.yml
  type: http
slug: resollo-com-authentication
source_filename: resollo-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/resollo-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: AgentApiKey\n  type: http\n  scheme: bearer\n  description: A per-user API key generated from the Resollo profile page (\"AI Agent Access\").\n    Identifies exactly one Resollo user; orders placed with it are attributed to that user.\n  sources:\n  - openapi/resollo-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/resollo-com/authentication/resollo-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Marketplace
- Artificial Intelligence
- Auctions
- Fixed‑price sales
---
