---
anonymous_access: false
api_key_in: []
api_specs:
- filename: transportial-com-openapi-generated.yml
  format: yaml
  label: Transportial API
  slug: transportial-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transportial-com/openapi/_ae-authored/transportial-com-openapi-generated.yml
auth_types: []
description: Transportial uses JWT bearer tokens. Obtain a token via the login endpoint and include it in the Authorization header as a Bearer token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Transportial Authentication
name_suffix: Authentication
oauth_flows: []
overview: Transportial declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Transportial
provider_slug: transportial-com
scheme_count: 1
schemes:
- evidence: 'Use the `access_token` in all subsequent requests:


    Authorization: Bearer eyJhbGciOiJIUzI1NiIs...'
  header: Authorization
  how_to_obtain: POST https://api.otms.transportial.com/api/user/login with JSON body containing username and password (or OTP). The response includes an `access_token`.
  location: header
  name: Bearer
  type: http-bearer
slug: transportial-com-authentication
source_filename: transportial-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.transportial.com/guides/authentication.md
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.transportial.com/guides/authentication.md\nsources:\n- https://docs.transportial.com/guides/authentication.md\n- https://docs.transportial.com/guides/onboarding.md\n- https://docs.transportial.com/guides/quickstart.md\ndescription: Transportial uses JWT bearer tokens. Obtain a token via the login endpoint and include it in the Authorization header as a Bearer\n  token.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Use the `access_token` in all subsequent requests:\n\n\n    Authorization: Bearer eyJhbGciOiJIUzI1NiIs...'\n  location: header\n  header: Authorization\n  how_to_obtain: POST https://api.otms.transportial.com/api/user/login with JSON body containing username and password (or OTP). The response\n    includes an `access_token`.\ndocs: https://docs.transportial.com/guides/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/transportial-com/authentication/transportial-com-authentication.yml
summary_line: 1 scheme
tags:
- Transport
- Logistics
- TMS
- Software-as-a-Service
---
