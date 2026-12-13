---
anonymous_access: false
api_key_in: []
api_specs:
- filename: swiftsign-ca-api-openapi.json
  format: json
  label: SwiftSign API API
  slug: swiftsign-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swiftsign-ca/openapi/_original/swiftsign-ca-api-openapi.json
auth_types: []
description: Authentication schemes for SwiftSign API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SwiftSign Authentication
name_suffix: Authentication
oauth_flows: []
overview: SwiftSign declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SwiftSign
provider_slug: swiftsign-ca
scheme_count: 1
schemes:
- evidence: Every endpoint except POST /api/v1/signup requires a Bearer API key in the Authorization header.
  header: Authorization
  how_to_obtain: POST /api/v1/signup returns an API key (sk_test_… or sk_live_…) which is then used as a Bearer token.
  location: header
  name: Bearer
  type: http-bearer
slug: swiftsign-ca-authentication
source_filename: swiftsign-ca-authentication.yml
source_heading: Authentication Profile
source_url: https://swiftsign.ca/docs
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://swiftsign.ca/docs\nsources:\n- https://swiftsign.ca/docs\ndescription: Authentication schemes for SwiftSign API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Every endpoint except POST /api/v1/signup requires a Bearer API key in the Authorization header.\n  location: header\n  header: Authorization\n  how_to_obtain: POST /api/v1/signup returns an API key (sk_test_… or sk_live_…) which is then used as a Bearer token.\ndocs: https://swiftsign.ca/docs\n"
source_yaml_url: https://artifacts.apis.io/swiftsign-ca/authentication/swiftsign-ca-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- E-Signature
- Developer Tools
- Open Source
- Canada
---
