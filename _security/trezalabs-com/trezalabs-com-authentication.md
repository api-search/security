---
anonymous_access: false
api_key_in: []
api_specs:
- filename: trezalabs-com-account-api-openapi.yml
  format: yaml
  label: Treza Account API
  slug: trezalabs-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trezalabs-com/openapi/trezalabs-com-account-api-openapi.yml
- filename: trezalabs-com-billing-api-openapi.yml
  format: yaml
  label: Treza Billing API
  slug: trezalabs-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trezalabs-com/openapi/trezalabs-com-billing-api-openapi.yml
- filename: trezalabs-com-pipelines-api-openapi.yml
  format: yaml
  label: Treza Pipelines API
  slug: trezalabs-com-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trezalabs-com/openapi/trezalabs-com-pipelines-api-openapi.yml
- filename: trezalabs-com-tools-api-openapi.yml
  format: yaml
  label: Treza Tools API
  slug: trezalabs-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trezalabs-com/openapi/trezalabs-com-tools-api-openapi.yml
- filename: trezalabs-com-x402-api-openapi.yml
  format: yaml
  label: Treza X402 API
  slug: trezalabs-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trezalabs-com/openapi/trezalabs-com-x402-api-openapi.yml
auth_types: []
description: Treza API authentication uses API keys sent as bearer tokens.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Treza Authentication
name_suffix: Authentication
oauth_flows: []
overview: Treza declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Treza
provider_slug: trezalabs-com
scheme_count: 1
schemes:
- evidence: A key looks like treza_live_... , is scoped to your account, and is sent as a bearer token.
  header: Authorization
  how_to_obtain: Create a key in the dashboard, open Settings and find API keys under Developer, give it a name and select permissions.
  location: header
  name: Treza API Key
  type: http-bearer
slug: trezalabs-com-authentication
source_filename: trezalabs-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.trezalabs.com/api/api-keys
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.trezalabs.com/api/api-keys\nsources:\n- https://docs.trezalabs.com/api/api-keys\n- https://www.trezalabs.com/blog/how-to-run-openclaw-in-docker-complete-setup-guide\n- https://docs.trezalabs.com/getting-started/concepts\n- https://docs.trezalabs.com/pipelines/quickstart\ndescription: Treza API authentication uses API keys sent as bearer tokens.\nschemes:\n- type: http-bearer\n  name: Treza API Key\n  evidence: A key looks like treza_live_... , is scoped to your account, and is sent as a bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in the dashboard, open Settings and find API keys under Developer, give it a name and select permissions.\ndocs: https://docs.trezalabs.com/api/api-keys\n"
source_yaml_url: https://artifacts.apis.io/trezalabs-com/authentication/trezalabs-com-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Video
- Generative Media
- Platform
- Automation
---
