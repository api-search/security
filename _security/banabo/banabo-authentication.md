---
anonymous_access: false
api_key_in: []
api_specs:
- filename: banabo-openapi-generated.yml
  format: yaml
  label: Banabo API
  slug: banabo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banabo/openapi/_ae-authored/banabo-openapi-generated.yml
auth_types: []
description: Authentication uses a bearer token sent in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Banabo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Banabo declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Banabo
provider_slug: banabo
scheme_count: 1
schemes:
- evidence: 'Use your strinkl app''s host and send your key as a bearer token:'
  header: Authorization
  how_to_obtain: Create an API key in Settings → API keys and copy the generated key.
  location: header
  name: Bearer
  type: http-bearer
slug: banabo-authentication
source_filename: banabo-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.strinkl.com/api.md
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.strinkl.com/api.md\nsources:\n- https://docs.strinkl.com/api.md\ndescription: Authentication uses a bearer token sent in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Use your strinkl app''s host and send your key as a bearer token:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in Settings → API keys and copy the generated key.\nnote: No OAuth flows, API‑key query parameters, or other authentication methods are documented on the page.\ndocs: https://docs.strinkl.com/api.md\n"
source_yaml_url: https://artifacts.apis.io/banabo/authentication/banabo-authentication.yml
summary_line: 1 scheme
tags:
- Content Analytics
- Creator Payments
---
