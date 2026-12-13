---
anonymous_access: false
api_key_in: []
api_specs:
- filename: unstuckapi-com-balance-api-openapi.yml
  format: yaml
  label: Unstuck Balance API
  slug: unstuckapi-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unstuckapi-com/openapi/unstuckapi-com-balance-api-openapi.yml
- filename: unstuckapi-com-checkout-api-openapi.yml
  format: yaml
  label: Unstuck Checkout API
  slug: unstuckapi-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unstuckapi-com/openapi/unstuckapi-com-checkout-api-openapi.yml
- filename: unstuckapi-com-tools-api-openapi.yml
  format: yaml
  label: Unstuck Tools API
  slug: unstuckapi-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unstuckapi-com/openapi/unstuckapi-com-tools-api-openapi.yml
auth_types: []
description: Authentication uses a Bearer token passed in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Unstuck Authentication
name_suffix: Authentication
oauth_flows: []
overview: Unstuck declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Unstuck
provider_slug: unstuckapi-com
scheme_count: 1
schemes:
- evidence: 'Authorization header Copy Authorization: Bearer YOUR_API_KEY'
  header: Authorization
  how_to_obtain: Obtain an API key from Unstuck; the key is used as a Bearer token in the Authorization header.
  location: header
  name: Bearer
  type: http-bearer
slug: unstuckapi-com-authentication
source_filename: unstuckapi-com-authentication.yml
source_heading: Authentication Profile
source_url: https://unstuckapi.com/tools/domain_info
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://unstuckapi.com/tools/domain_info\nsources:\n- https://unstuckapi.com/tools/domain_info\ndescription: Authentication uses a Bearer token passed in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Authorization header Copy Authorization: Bearer YOUR_API_KEY'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain an API key from Unstuck; the key is used as a Bearer token in the Authorization header.\ndocs: https://unstuckapi.com/tools/domain_info\n"
source_yaml_url: https://artifacts.apis.io/unstuckapi-com/authentication/unstuckapi-com-authentication.yml
summary_line: 1 scheme
tags:
- Lead Generation
- AI Agents
- Data API
- Pay-per-call
- Market Research
- SEC Data
---
