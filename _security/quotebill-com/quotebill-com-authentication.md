---
anonymous_access: false
api_key_in: []
api_specs:
- filename: quotebill-com-account-api-openapi.yml
  format: yaml
  label: QuoteBill Account API
  slug: quotebill-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotebill-com/openapi/quotebill-com-account-api-openapi.yml
- filename: quotebill-com-calculation-api-openapi.yml
  format: yaml
  label: QuoteBill Calculation API
  slug: quotebill-com-calculation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotebill-com/openapi/quotebill-com-calculation-api-openapi.yml
- filename: quotebill-com-catalogue-api-openapi.yml
  format: yaml
  label: QuoteBill Catalogue API
  slug: quotebill-com-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotebill-com/openapi/quotebill-com-catalogue-api-openapi.yml
- filename: quotebill-com-documents-api-openapi.yml
  format: yaml
  label: QuoteBill Documents API
  slug: quotebill-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotebill-com/openapi/quotebill-com-documents-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: QuoteBill Authentication
name_suffix: Authentication
oauth_flows: []
overview: QuoteBill secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: QuoteBill
provider_slug: quotebill-com
scheme_count: 1
schemes:
- bearerFormat: qbk_ followed by 32 characters a-z and 2-7
  description: 'A personal API key from QuoteBill Company settings. Scopes: documents:create, documents:read.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/quotebill-com-openapi.yml
  type: http
slug: quotebill-com-authentication
source_filename: quotebill-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/quotebill-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: qbk_ followed by 32 characters a-z and 2-7\n  description: 'A personal API key from QuoteBill Company settings. Scopes: documents:create,\n    documents:read.'\n  sources:\n  - openapi/quotebill-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/quotebill-com/authentication/quotebill-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Invoicing
- Quotations
- Templates
- Freelancers
- Accountants
---
