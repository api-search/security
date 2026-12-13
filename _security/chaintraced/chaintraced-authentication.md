---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: chaintraced-batch-api-openapi.yml
  format: yaml
  label: ChainTraced Batch API
  slug: chaintraced-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-batch-api-openapi.yml
- filename: chaintraced-callback-api-openapi.yml
  format: yaml
  label: ChainTraced Callback API
  slug: chaintraced-callback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-callback-api-openapi.yml
- filename: chaintraced-certificate-templates-api-openapi.yml
  format: yaml
  label: ChainTraced Certificate Templates API
  slug: chaintraced-certificate-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-certificate-templates-api-openapi.yml
- filename: chaintraced-certificates-api-openapi.yml
  format: yaml
  label: ChainTraced Certificates API
  slug: chaintraced-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-certificates-api-openapi.yml
- filename: chaintraced-class-standard-api-openapi.yml
  format: yaml
  label: ChainTraced Class Standard API
  slug: chaintraced-class-standard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-class-standard-api-openapi.yml
- filename: chaintraced-custom-characteristics-api-openapi.yml
  format: yaml
  label: ChainTraced Custom Characteristics API
  slug: chaintraced-custom-characteristics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-custom-characteristics-api-openapi.yml
- filename: chaintraced-custom-fields-api-openapi.yml
  format: yaml
  label: ChainTraced Custom Fields API
  slug: chaintraced-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-custom-fields-api-openapi.yml
- filename: chaintraced-manufacturing-lot-api-openapi.yml
  format: yaml
  label: ChainTraced Manufacturing Lot API
  slug: chaintraced-manufacturing-lot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-manufacturing-lot-api-openapi.yml
- filename: chaintraced-material-standard-api-openapi.yml
  format: yaml
  label: ChainTraced Material Standard API
  slug: chaintraced-material-standard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-material-standard-api-openapi.yml
- filename: chaintraced-part-approvals-api-openapi.yml
  format: yaml
  label: ChainTraced Part Approvals API
  slug: chaintraced-part-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-part-approvals-api-openapi.yml
- filename: chaintraced-product-branding-api-openapi.yml
  format: yaml
  label: ChainTraced Product Branding API
  slug: chaintraced-product-branding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-product-branding-api-openapi.yml
- filename: chaintraced-products-api-openapi.yml
  format: yaml
  label: ChainTraced Products API
  slug: chaintraced-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-products-api-openapi.yml
- filename: chaintraced-traceback-api-openapi.yml
  format: yaml
  label: ChainTraced Traceback API
  slug: chaintraced-traceback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-traceback-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: ChainTraced Authentication
name_suffix: Authentication
oauth_flows: []
overview: ChainTraced secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ChainTraced
provider_slug: chaintraced
scheme_count: 1
schemes:
- description: 'Add the following to your request header: `Authorization: API-KEY <key>`, where the key is the API key generated in the ChainTraced admin panel'
  in: header
  name: ApiKeyAuth
  parameter: Authorization
  sources:
  - openapi/chaintraced-demo-openapi.json
  type: apiKey
slug: chaintraced-authentication
source_filename: chaintraced-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/chaintraced-demo-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'Add the following to your request header: `Authorization: API-KEY <key>`, where\n    the key is the API key generated in the ChainTraced admin panel'\n  sources:\n  - openapi/chaintraced-demo-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/chaintraced/authentication/chaintraced-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Supply Chain
- Traceability
- Sustainability
- Metals
- Platform
---
