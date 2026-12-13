---
anonymous_access: false
api_key_in: []
api_specs:
- filename: slideless-ai-openapi-generated.yml
  format: yaml
  label: Slideless API
  slug: slideless-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slideless-ai/openapi/_ae-authored/slideless-ai-openapi-generated.yml
auth_types: []
description: Slideless authenticates API requests using a standard bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Slideless Authentication
name_suffix: Authentication
oauth_flows: []
overview: Slideless declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Slideless
provider_slug: slideless-ai
scheme_count: 1
schemes:
- evidence: 'If you call the HTTP API directly, send the key as a bearer token: Authorization: Bearer cko_your_organization_api_key'
  header: Authorization
  how_to_obtain: Create an API key via the CLI OTP flow (POST /cliRequestSignupOtp then POST /cliCompleteSignup) or via the dashboard at Organization → API Keys.
  location: header
  name: Bearer token
  type: http-bearer
slug: slideless-ai-authentication
source_filename: slideless-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.slideless.ai/concepts/api-keys
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.slideless.ai/concepts/api-keys\nsources:\n- https://docs.slideless.ai/concepts/api-keys\n- https://docs.slideless.ai/api-reference/authentication\n- https://docs.slideless.ai/api-reference/verify-api-key\n- https://docs.slideless.ai/concepts/share-tokens\ndescription: Slideless authenticates API requests using a standard bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'If you call the HTTP API directly, send the key as a bearer token: Authorization: Bearer cko_your_organization_api_key'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key via the CLI OTP flow (POST /cliRequestSignupOtp then POST /cliCompleteSignup) or via the dashboard at Organization\n    → API Keys.\ndocs: https://docs.slideless.ai/concepts/api-keys\n"
source_yaml_url: https://artifacts.apis.io/slideless-ai/authentication/slideless-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Presentation
- Collaboration
---
