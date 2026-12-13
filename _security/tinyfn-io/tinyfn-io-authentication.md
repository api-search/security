---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tinyfn-io-openapi-generated.yml
  format: yaml
  label: TinyFn API
  slug: tinyfn-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyfn-io/openapi/_ae-authored/tinyfn-io-openapi-generated.yml
auth_types: []
description: Authentication schemes for TinyFn
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TinyFn Authentication
name_suffix: Authentication
oauth_flows: []
overview: TinyFn declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: TinyFn
provider_slug: tinyfn-io
scheme_count: 1
schemes:
- evidence: 'All TinyFn API requests require authentication via an API key. Include your key in the X-API-Key header:'
  header: X-API-Key
  how_to_obtain: Sign up for a free account; your API key will be displayed on the dashboard.
  location: header
  name: API Key
  type: apiKey
slug: tinyfn-io-authentication
source_filename: tinyfn-io-authentication.yml
source_heading: Authentication Profile
source_url: https://tinyfn.io/docs/authentication
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://tinyfn.io/docs/authentication\nsources:\n- https://tinyfn.io/docs/authentication\n- https://docs.tinyfn.io/docs/authentication\n- https://tinyfn.io/docs/api-reference/generator-utilities/generate-token\n- https://tinyfn.io/docs/quickstart\ndescription: Authentication schemes for TinyFn\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'All TinyFn API requests require authentication via an API key. Include your key in the X-API-Key header:'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Sign up for a free account; your API key will be displayed on the dashboard.\nnote: No OAuth2, HTTP Bearer, or other authentication methods are documented.\ndocs: https://tinyfn.io/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/tinyfn-io/authentication/tinyfn-io-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Tools
- MCP
- Utilities
---
