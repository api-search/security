---
anonymous_access: false
api_key_in: []
api_specs:
- filename: waafir-io-openapi-generated.yml
  format: yaml
  label: Waafir Data Room API
  slug: waafir-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waafir-io/openapi/_ae-authored/waafir-io-openapi-generated.yml
auth_types: []
description: 'Every /v1 request is authenticated. From your own systems, authenticate with a personal access token (PAT) sent as a bearer token: Authorization: Bearer waafir_pat…'
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Waafir Data Room Authentication
name_suffix: Authentication
oauth_flows: []
overview: Waafir Data Room declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Waafir Data Room
provider_slug: waafir-io
scheme_count: 1
schemes:
- evidence: 'Every /v1 request is authenticated. From your own systems, authenticate with a personal access token (PAT) sent as a bearer token: Authorization : Bearer waafir_pat_…'
  header: Authorization
  how_to_obtain: Issue, restrict and revoke tokens under Settings → AI → Developer access (API tokens).
  location: header
  name: Personal Access Token
  type: http-bearer
slug: waafir-io-authentication
source_filename: waafir-io-authentication.yml
source_heading: Authentication Profile
source_url: https://www.waafir.io/docs/platform-api/authentication
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.waafir.io/docs/platform-api/authentication\nsources:\n- https://www.waafir.io/docs/platform-api/authentication\n- https://www.waafir.io/docs/connect-ai-tools/personal-access-tokens\n- https://www.waafir.io/docs/connect-ai-tools/setup\n- https://www.waafir.io/docs/getting-started\ndescription: 'Every /v1 request is authenticated. From your own systems, authenticate with a personal access token (PAT) sent as a bearer token:\n  Authorization: Bearer waafir_pat…'\nschemes:\n- type: http-bearer\n  name: Personal Access Token\n  evidence: 'Every /v1 request is authenticated. From your own systems, authenticate with a personal access token (PAT) sent as a bearer token:\n    Authorization : Bearer waafir_pat_…'\n  location: header\n  header: Authorization\n  how_to_obtain: Issue, restrict and revoke tokens under Settings → AI → Developer access (API tokens).\nnote: No OAuth2,\
  \ apiKey, or other authentication schemes are documented.\ndocs: https://www.waafir.io/docs/platform-api/authentication\n"
source_yaml_url: https://artifacts.apis.io/waafir-io/authentication/waafir-io-authentication.yml
summary_line: 1 scheme
tags:
- Data Rooms
- Deal Tech
- Artificial Intelligence
- Deal Intelligence
---
