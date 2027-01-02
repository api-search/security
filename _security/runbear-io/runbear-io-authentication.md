---
anonymous_access: false
api_key_in: []
api_specs:
- filename: runbear-io-openapi-generated.yml
  format: yaml
  label: Runbear API
  slug: runbear-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runbear-io/openapi/_ae-authored/runbear-io-openapi-generated.yml
auth_types: []
description: Runbear API authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Runbear Authentication
name_suffix: Authentication
oauth_flows: []
overview: Runbear declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Runbear
provider_slug: runbear-io
scheme_count: 1
schemes:
- evidence: Every REST API request authenticates as your organization with an API key , sent as a bearer token.
  header: Authorization
  how_to_obtain: Create an organization API key in the Settings → API keys page or via the API (POST /v1/api-keys). The key is shown once and must be stored securely.
  location: header
  name: API key
  type: http-bearer
slug: runbear-io-authentication
source_filename: runbear-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.runbear.io/api/api-keys
source_yaml: "generated: '2026-12-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.runbear.io/api/api-keys\nsources:\n- https://docs.runbear.io/api/api-keys\n- https://docs.runbear.io/api/web-sdk/authentication\n- https://docs.runbear.io/getting-started\n- https://runbear.io/use-cases/customer-onboarding-nudge-pipeline-madness\ndescription: Runbear API authentication\nschemes:\n- type: http-bearer\n  name: API key\n  evidence: Every REST API request authenticates as your organization with an API key , sent as a bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an organization API key in the Settings → API keys page or via the API (POST /v1/api-keys). The key is shown once and\n    must be stored securely.\nnote: No other authentication schemes (e.g., OAuth) are documented on the provided pages.\ndocs: https://docs.runbear.io/api/api-keys\n"
source_yaml_url: https://artifacts.apis.io/runbear-io/authentication/runbear-io-authentication.yml
summary_line: 1 scheme
tags:
- AI
- Collaboration
- Slack
- Microsoft Teams
- HubSpot
- No-code
---
