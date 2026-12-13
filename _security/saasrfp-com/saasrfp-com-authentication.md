---
anonymous_access: false
api_key_in: []
api_specs:
- filename: saasrfp-com-bids-api-openapi.yml
  format: yaml
  label: SaaS RFP Bids API
  slug: saasrfp-com-bids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasrfp-com/openapi/saasrfp-com-bids-api-openapi.yml
- filename: saasrfp-com-me-api-openapi.yml
  format: yaml
  label: SaaS RFP Me API
  slug: saasrfp-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasrfp-com/openapi/saasrfp-com-me-api-openapi.yml
- filename: saasrfp-com-products-api-openapi.yml
  format: yaml
  label: SaaS RFP Products API
  slug: saasrfp-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasrfp-com/openapi/saasrfp-com-products-api-openapi.yml
- filename: saasrfp-com-rfps-api-openapi.yml
  format: yaml
  label: SaaS RFP Rfps API
  slug: saasrfp-com-rfps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasrfp-com/openapi/saasrfp-com-rfps-api-openapi.yml
- filename: saasrfp-com-search-api-openapi.yml
  format: yaml
  label: SaaS RFP Search API
  slug: saasrfp-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasrfp-com/openapi/saasrfp-com-search-api-openapi.yml
- filename: saasrfp-com-vendors-api-openapi.yml
  format: yaml
  label: SaaS RFP Vendors API
  slug: saasrfp-com-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasrfp-com/openapi/saasrfp-com-vendors-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: SaaS RFP Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: SaaS RFP secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: SaaS RFP
provider_slug: saasrfp-com
scheme_count: 2
schemes:
- description: A personal token from /settings, or an OAuth access token.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/saasrfp-com-openapi.json
  type: http
- flows:
  - authorizationUrl: https://saasrfp.com/oauth/authorize
    flow: authorizationCode
    scopes: 2
    tokenUrl: https://saasrfp.com/oauth/token
  name: oauth2
  sources:
  - openapi/saasrfp-com-openapi.json
  type: oauth2
slug: saasrfp-com-authentication
source_filename: saasrfp-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/saasrfp-com-openapi.json\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: A personal token from /settings, or an OAuth access token.\n  sources:\n  - openapi/saasrfp-com-openapi.json\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://saasrfp.com/oauth/authorize\n    tokenUrl: https://saasrfp.com/oauth/token\n    scopes: 2\n  sources:\n  - openapi/saasrfp-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/saasrfp-com/authentication/saasrfp-com-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Software-as-a-Service
- Marketplace
- Procurement
- Pricing
- B2B
---
