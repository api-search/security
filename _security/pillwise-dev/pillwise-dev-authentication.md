---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pillwise-dev-cabinet-api-openapi.yml
  format: yaml
  label: Pillwise Cabinet API
  slug: pillwise-dev-cabinet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pillwise-dev/openapi/pillwise-dev-cabinet-api-openapi.yml
- filename: pillwise-dev-index-api-openapi.yml
  format: yaml
  label: Pillwise Index API
  slug: pillwise-dev-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pillwise-dev/openapi/pillwise-dev-index-api-openapi.yml
- filename: pillwise-dev-meta-api-openapi.yml
  format: yaml
  label: Pillwise Meta API
  slug: pillwise-dev-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pillwise-dev/openapi/pillwise-dev-meta-api-openapi.yml
- filename: pillwise-dev-webhooks-api-openapi.yml
  format: yaml
  label: Pillwise Webhooks API
  slug: pillwise-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pillwise-dev/openapi/pillwise-dev-webhooks-api-openapi.yml
auth_types: []
description: Bearer token authentication via Authorization header
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Pillwise Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pillwise declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Pillwise
provider_slug: pillwise-dev
scheme_count: 1
schemes:
- evidence: 'Every Index and Cabinet call takes: Authorization: Bearer pw_live_…'
  header: Authorization
  how_to_obtain: Mint a key in the Pillwise dashboard (sandbox keys start with pw_test_, production keys start with pw_live_)
  location: header
  name: Bearer
  type: http-bearer
slug: pillwise-dev-authentication
source_filename: pillwise-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://pillwise.dev/docs/auth
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://pillwise.dev/docs/auth\nsources:\n- https://pillwise.dev/docs/auth\n- https://pillwise.dev/docs/quickstart\n- https://pillwise.dev/docs/mcp\ndescription: Bearer token authentication via Authorization header\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Every Index and Cabinet call takes: Authorization: Bearer pw_live_…'\n  location: header\n  header: Authorization\n  how_to_obtain: Mint a key in the Pillwise dashboard (sandbox keys start with pw_test_, production keys start with pw_live_)\ndocs: https://pillwise.dev/docs/auth\n"
source_yaml_url: https://artifacts.apis.io/pillwise-dev/authentication/pillwise-dev-authentication.yml
summary_line: 1 scheme
tags:
- Health
- Medication
- Lookup
- Healthcare
---
