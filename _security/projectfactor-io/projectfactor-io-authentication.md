---
anonymous_access: false
api_key_in: []
api_specs:
- filename: projectfactor-io-bounties-api-openapi.yml
  format: yaml
  label: FACTOR — Integer Factorization Bounties Bounties API
  slug: projectfactor-io-bounties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectfactor-io/openapi/projectfactor-io-bounties-api-openapi.yml
- filename: projectfactor-io-bounty-requests-api-openapi.yml
  format: yaml
  label: FACTOR — Integer Factorization Bounties Bounty Requests API
  slug: projectfactor-io-bounty-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectfactor-io/openapi/projectfactor-io-bounty-requests-api-openapi.yml
- filename: projectfactor-io-capabilities-api-openapi.yml
  format: yaml
  label: FACTOR — Integer Factorization Bounties Capabilities API
  slug: projectfactor-io-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectfactor-io/openapi/projectfactor-io-capabilities-api-openapi.yml
- filename: projectfactor-io-clients-api-openapi.yml
  format: yaml
  label: FACTOR — Integer Factorization Bounties Clients API
  slug: projectfactor-io-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectfactor-io/openapi/projectfactor-io-clients-api-openapi.yml
- filename: projectfactor-io-openapi-json-api-openapi.yml
  format: yaml
  label: FACTOR — Integer Factorization Bounties Openapi.json API
  slug: projectfactor-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectfactor-io/openapi/projectfactor-io-openapi-json-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: FACTOR — Integer Factorization Bounties Authentication
name_suffix: Authentication
oauth_flows: []
overview: FACTOR — Integer Factorization Bounties secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: FACTOR — Integer Factorization Bounties
provider_slug: projectfactor-io
scheme_count: 1
schemes:
- description: client_token issued by issue_client_token or POST /api/v1/clients; never a tool argument.
  name: ClientToken
  scheme: bearer
  sources:
  - openapi/projectfactor-io-openapi.json
  type: http
slug: projectfactor-io-authentication
source_filename: projectfactor-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/projectfactor-io-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: ClientToken\n  type: http\n  scheme: bearer\n  description: client_token issued by issue_client_token or POST /api/v1/clients; never a tool\n    argument.\n  sources:\n  - openapi/projectfactor-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/projectfactor-io/authentication/projectfactor-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Blockchain
- Cryptography
- Bounty
---
