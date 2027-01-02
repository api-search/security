---
anonymous_access: false
api_key_in: []
api_specs:
- filename: inconvo-openapi-generated.yml
  format: yaml
  label: Inconvo API
  slug: inconvo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inconvo/openapi/_ae-authored/inconvo-openapi-generated.yml
auth_types: []
description: Inconvo uses an API key for authentication.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Inconvo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Inconvo declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Inconvo
provider_slug: inconvo
scheme_count: 1
schemes:
- evidence: Create an API key . Paste your Inconvo API key into your .env file.
  how_to_obtain: Generate an API key in the Inconvo Dashboard.
  name: INCONVO_API_KEY
  type: apiKey
slug: inconvo-authentication
source_filename: inconvo-authentication.yml
source_heading: Authentication Profile
source_url: https://inconvo.com/docs/getting-started
source_yaml: "generated: '2026-12-17'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://inconvo.com/docs/getting-started\nsources:\n- https://inconvo.com/docs/getting-started\n- https://inconvo.com/docs/getting-started/quickstart\n- https://inconvo.com/docs/examples/multi-tenant-setup\ndescription: Inconvo uses an API key for authentication.\nschemes:\n- type: apiKey\n  name: INCONVO_API_KEY\n  evidence: Create an API key . Paste your Inconvo API key into your .env file.\n  how_to_obtain: Generate an API key in the Inconvo Dashboard.\nnote: The documentation does not specify where the API key should be sent (header, query, or body).\ndocs: https://inconvo.com/docs/getting-started\n"
source_yaml_url: https://artifacts.apis.io/inconvo/authentication/inconvo-authentication.yml
summary_line: 1 scheme
tags:
- Data
- Platform
- Developer Tools
- Integration
---
