---
anonymous_access: false
api_key_in: []
api_specs:
- filename: useclick-io-openapi-generated.yml
  format: yaml
  label: UseClick API
  slug: useclick-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useclick-io/openapi/_ae-authored/useclick-io-openapi-generated.yml
auth_types: []
description: Authentication methods published on the useClick documentation pages.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: UseClick Authentication
name_suffix: Authentication
oauth_flows: []
overview: UseClick declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: UseClick
provider_slug: useclick-io
scheme_count: 1
schemes:
- evidence: Send the key in the Authorization header as a bearer token.
  header: Authorization
  how_to_obtain: Create a key in the dashboard under API keys (Account → MCP & API keys) and copy the uc_live_... value.
  location: header
  name: API Key
  type: http-bearer
slug: useclick-io-authentication
source_filename: useclick-io-authentication.yml
source_heading: Authentication Profile
source_url: https://useclick.io/docs/api-keys
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://useclick.io/docs/api-keys\nsources:\n- https://useclick.io/docs/api-keys\n- https://useclick.io/docs/custom-domain\n- https://useclick.io/docs/link-in-bio\n- https://useclick.io/docs/website-analytics\ndescription: Authentication methods published on the useClick documentation pages.\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: Send the key in the Authorization header as a bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in the dashboard under API keys (Account → MCP & API keys) and copy the uc_live_... value.\ndocs: https://useclick.io/docs/api-keys\n"
source_yaml_url: https://artifacts.apis.io/useclick-io/authentication/useclick-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- URL Shorteners
- Link-in-bio
- Cookieless Analytics
- Marketing
---
