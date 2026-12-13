---
anonymous_access: false
api_key_in: []
api_specs:
- filename: reporters-io-account-api-openapi.yml
  format: yaml
  label: Reporters.io Account API
  slug: reporters-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reporters-io/openapi/reporters-io-account-api-openapi.yml
- filename: reporters-io-metadata-api-openapi.yml
  format: yaml
  label: Reporters.io Metadata API
  slug: reporters-io-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reporters-io/openapi/reporters-io-metadata-api-openapi.yml
- filename: reporters-io-outlets-api-openapi.yml
  format: yaml
  label: Reporters.io Outlets API
  slug: reporters-io-outlets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reporters-io/openapi/reporters-io-outlets-api-openapi.yml
- filename: reporters-io-reporters-api-openapi.yml
  format: yaml
  label: Reporters.io Reporters API
  slug: reporters-io-reporters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reporters-io/openapi/reporters-io-reporters-api-openapi.yml
auth_types: []
description: Reporters.io uses a single authentication scheme where an API key is sent as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Reporters.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: Reporters.io declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Reporters.io
provider_slug: reporters-io
scheme_count: 1
schemes:
- evidence: Send your API key in the Authorization header.
  name: Authorization
  type: apiKey
slug: reporters-io-authentication
source_filename: reporters-io-authentication.yml
source_heading: Authentication Profile
source_url: https://reporters.io/docs/authentication
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://reporters.io/docs/authentication\nsources:\n- https://reporters.io/docs/authentication\n- https://reporters.io/docs/quickstart\ndescription: Reporters.io uses a single authentication scheme where an API key is sent as a Bearer token in the Authorization header.\nschemes:\n- type: apiKey\n  name: Authorization\n  evidence: Send your API key in the Authorization header.\ndocs: https://reporters.io/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/reporters-io/authentication/reporters-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Journalism
- Database
- MCP
---
