---
anonymous_access: false
api_key_in: []
api_specs:
- filename: unibright-account-api-openapi.yml
  format: yaml
  label: Unibright Account API
  slug: unibright-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unibright/openapi/unibright-account-api-openapi.yml
- filename: unibright-notarizations-api-openapi.yml
  format: yaml
  label: Unibright Notarizations API
  slug: unibright-notarizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unibright/openapi/unibright-notarizations-api-openapi.yml
- filename: unibright-synctree-api-openapi.yml
  format: yaml
  label: Unibright Sync Tree API
  slug: unibright-synctree-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unibright/openapi/unibright-synctree-api-openapi.yml
- filename: unibright-verifications-api-openapi.yml
  format: yaml
  label: Unibright Verifications API
  slug: unibright-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unibright/openapi/unibright-verifications-api-openapi.yml
- filename: unibright-work-groups-api-openapi.yml
  format: yaml
  label: Unibright Work Groups API
  slug: unibright-work-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unibright/openapi/unibright-work-groups-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Unibright Authentication
name_suffix: Authentication
oauth_flows: []
overview: Unibright secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Unibright
provider_slug: unibright
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: Please enter a valid token
  name: Bearer
  scheme: Bearer
  sources:
  - openapi/unibright-openapi.yml
  - https://one.unibright.io/api.html
  type: http
slug: unibright-authentication
source_filename: unibright-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://one.unibright.io/api.html\ndocs: https://one.unibright.io/api.html#authentication\nsummary:\n  types:\n  - http\nschemes:\n- name: Bearer\n  type: http\n  scheme: Bearer\n  bearerFormat: JWT\n  description: Please enter a valid token\n  sources:\n  - openapi/unibright-openapi.yml\n  - https://one.unibright.io/api.html\ntoken_issuance:\n  operation: POST /api/account/token\n  request: 'JSON body {\"username\": \"<account email>\", \"password\": \"...\"} (Credentials model)'\n  lifetime: JWT token is valid for 24 hours\n  usage: 'Authorization: Bearer <token>'\n  note: Token is obtained with the Unibright ONE account username/password (resource-owner credentials), not OAuth. Accounts are set up on request (mail@unibright.io); 2FA with an authenticator app is optional in account settings. Endpoint documented only; not called.\nsignatures:\n  description: 'Notarization signatures are SHA256(payload + user + userSecret)\
  \ when a UserSecret is supplied, otherwise SHA256(payload + user); user defaults to the account email address.'\n  source: https://one.unibright.io/api.html\n"
source_yaml_url: https://artifacts.apis.io/unibright/authentication/unibright-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Blockchain
- Enterprise Blockchain
- Notarization
- Process Synchronization
- Verification
- Supply Chain
- Ethereum
---
