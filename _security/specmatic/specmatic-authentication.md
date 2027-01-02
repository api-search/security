---
anonymous_access: false
api_key_in: []
api_specs:
- filename: specmatic-openapi-generated.yml
  format: yaml
  label: Specmatic API
  slug: specmatic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specmatic/openapi/_ae-authored/specmatic-openapi-generated.yml
auth_types: []
description: Authentication schemes supported by Specmatic as described in the documentation.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Specmatic Authentication
name_suffix: Authentication
oauth_flows: []
overview: Specmatic declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Specmatic
provider_slug: specmatic
scheme_count: 1
schemes:
- authorize_url: https://example.com/auth
  evidence: 'Specmatic supports these OpenAPI security schemes: OAuth2'
  flows:
  - authorizationCode
  header: Authorization
  how_to_obtain: 'Provide the raw token value via environment properties or specmatic.yaml; Specmatic will construct the Authorization: Bearer <token> header automatically.'
  location: header
  name: oAuth2AuthCode
  type: oauth2
slug: specmatic-authentication
source_filename: specmatic-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.specmatic.io/features/authentication
source_yaml: "generated: '2026-12-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.specmatic.io/features/authentication\nsources:\n- https://docs.specmatic.io/features/authentication\n- https://docs.specmatic.io/getting_started\n- https://docs.specmatic.io/enterprise_onboarding\n- https://docs.specmatic.io/getting_started/cli_quick_start\ndescription: Authentication schemes supported by Specmatic as described in the documentation.\nschemes:\n- type: oauth2\n  name: oAuth2AuthCode\n  evidence: 'Specmatic supports these OpenAPI security schemes: OAuth2'\n  location: header\n  header: Authorization\n  flows:\n  - authorizationCode\n  authorize_url: https://example.com/auth\n  how_to_obtain: 'Provide the raw token value via environment properties or specmatic.yaml; Specmatic will construct the Authorization: Bearer\n    <token> header automatically.'\ndocs: https://docs.specmatic.io/features/authentication\nnote: 4 extracted row(s) were dropped because\
  \ their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/specmatic/authentication/specmatic-authentication.yml
summary_line: 1 scheme
tags:
- API Contract Testing
- API Governance
- API Mocking
- Backward Compatibility
- Contract-Driven Development
- Service Virtualization
---
