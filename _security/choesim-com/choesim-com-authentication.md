---
anonymous_access: false
api_key_in: []
api_specs:
- filename: choesim-com-account-api-openapi.yml
  format: yaml
  label: ChoEsim Account API
  slug: choesim-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choesim-com/openapi/choesim-com-account-api-openapi.yml
- filename: choesim-com-catalogue-api-openapi.yml
  format: yaml
  label: ChoEsim Catalogue API
  slug: choesim-com-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choesim-com/openapi/choesim-com-catalogue-api-openapi.yml
- filename: choesim-com-esims-api-openapi.yml
  format: yaml
  label: ChoEsim E SIMs API
  slug: choesim-com-esims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choesim-com/openapi/choesim-com-esims-api-openapi.yml
- filename: choesim-com-events-and-webhooks-api-openapi.yml
  format: yaml
  label: ChoEsim Events and webhooks API
  slug: choesim-com-events-and-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choesim-com/openapi/choesim-com-events-and-webhooks-api-openapi.yml
- filename: choesim-com-orders-api-openapi.yml
  format: yaml
  label: ChoEsim Orders API
  slug: choesim-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choesim-com/openapi/choesim-com-orders-api-openapi.yml
- filename: choesim-com-sandbox-api-openapi.yml
  format: yaml
  label: ChoEsim Sandbox API
  slug: choesim-com-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choesim-com/openapi/choesim-com-sandbox-api-openapi.yml
- filename: choesim-com-wallet-api-openapi.yml
  format: yaml
  label: ChoEsim Wallet API
  slug: choesim-com-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choesim-com/openapi/choesim-com-wallet-api-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ChoEsim Authentication
name_suffix: Authentication
oauth_flows: []
overview: ChoEsim declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ChoEsim
provider_slug: choesim-com
scheme_count: 1
schemes:
- evidence: 'Every request sends Authorization: Bearer <your key> . Never put the key in a URL or in client-side code.'
  header: Authorization
  location: header
  name: Bearer
  type: http-bearer
slug: choesim-com-authentication
source_filename: choesim-com-authentication.yml
source_heading: Authentication Profile
source_url: https://choesim.com/partners/docs/quick-start/
source_yaml: "generated: '2026-12-06'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://choesim.com/partners/docs/quick-start/\nsources:\n- https://choesim.com/partners/docs/quick-start/\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Every request sends Authorization: Bearer <your key> . Never put the key in a URL or in client-side code.'\n  location: header\n  header: Authorization\ndocs: https://choesim.com/partners/docs/quick-start/\n"
source_yaml_url: https://artifacts.apis.io/choesim-com/authentication/choesim-com-authentication.yml
summary_line: 1 scheme
tags:
- eSIM
- Travel
- Wholesale
- Partners
---
