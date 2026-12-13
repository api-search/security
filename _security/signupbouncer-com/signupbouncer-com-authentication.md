---
anonymous_access: false
api_key_in: []
api_specs:
- filename: signupbouncer-com-apps-api-openapi.yml
  format: yaml
  label: SignupBouncer Apps API
  slug: signupbouncer-com-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signupbouncer-com/openapi/signupbouncer-com-apps-api-openapi.yml
- filename: signupbouncer-com-check-api-openapi.yml
  format: yaml
  label: SignupBouncer Check API
  slug: signupbouncer-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signupbouncer-com/openapi/signupbouncer-com-check-api-openapi.yml
- filename: signupbouncer-com-confirm-api-openapi.yml
  format: yaml
  label: SignupBouncer Confirm API
  slug: signupbouncer-com-confirm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signupbouncer-com/openapi/signupbouncer-com-confirm-api-openapi.yml
- filename: signupbouncer-com-hook-api-openapi.yml
  format: yaml
  label: SignupBouncer Hook API
  slug: signupbouncer-com-hook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signupbouncer-com/openapi/signupbouncer-com-hook-api-openapi.yml
- filename: signupbouncer-com-hooks-api-openapi.yml
  format: yaml
  label: SignupBouncer Hooks API
  slug: signupbouncer-com-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signupbouncer-com/openapi/signupbouncer-com-hooks-api-openapi.yml
- filename: signupbouncer-com-status-json-api-openapi.yml
  format: yaml
  label: SignupBouncer Status.json API
  slug: signupbouncer-com-status-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signupbouncer-com/openapi/signupbouncer-com-status-json-api-openapi.yml
auth_types: []
description: SignupBouncer authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SignupBouncer Authentication
name_suffix: Authentication
oauth_flows: []
overview: SignupBouncer declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SignupBouncer
provider_slug: signupbouncer-com
scheme_count: 1
schemes:
- evidence: 'headers: { authorization: `Bearer ${key}`'
  header: authorization
  how_to_obtain: Set SIGNUPBOUNCER_API_KEY in your environment and pass it as the Bearer token in the Authorization header.
  location: header
  name: Bearer
  type: http-bearer
slug: signupbouncer-com-authentication
source_filename: signupbouncer-com-authentication.yml
source_heading: Authentication Profile
source_url: https://signupbouncer.com/docs/code/firebase
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://signupbouncer.com/docs/code/firebase\nsources:\n- https://signupbouncer.com/docs/code/firebase\n- https://signupbouncer.com/docs/code/better-auth\n- https://signupbouncer.com/docs/code/better-auth.md\n- https://signupbouncer.com/integrations/better-auth\ndescription: SignupBouncer authentication\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'headers: { authorization: `Bearer ${key}`'\n  location: header\n  header: authorization\n  how_to_obtain: Set SIGNUPBOUNCER_API_KEY in your environment and pass it as the Bearer token in the Authorization header.\ndocs: https://signupbouncer.com/docs/code/firebase\n"
source_yaml_url: https://artifacts.apis.io/signupbouncer-com/authentication/signupbouncer-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
---
