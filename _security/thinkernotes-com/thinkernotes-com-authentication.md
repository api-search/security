---
anonymous_access: false
api_key_in: []
api_specs:
- filename: thinkernotes-com-openapi-generated.yml
  format: yaml
  label: ThinkerNotes API
  slug: thinkernotes-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thinkernotes-com/openapi/_ae-authored/thinkernotes-com-openapi-generated.yml
auth_types: []
description: Authentication for ThinkerNotes
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ThinkerNotes Authentication
name_suffix: Authentication
oauth_flows: []
overview: ThinkerNotes declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ThinkerNotes
provider_slug: thinkernotes-com
scheme_count: 1
schemes:
- evidence: 'Every request authenticates the same way, whether it''s a REST call or an MCP client: a bearer token in the Authorization header.'
  header: Authorization
  how_to_obtain: Create an API token in Settings → API tokens; the token is shown once as a plaintext string and then stored as a digest.
  location: header
  name: Bearer
  type: http-bearer
slug: thinkernotes-com-authentication
source_filename: thinkernotes-com-authentication.yml
source_heading: Authentication Profile
source_url: https://thinkernotes.com/docs/developers
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://thinkernotes.com/docs/developers\nsources:\n- https://thinkernotes.com/docs/developers\ndescription: Authentication for ThinkerNotes\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Every request authenticates the same way, whether it''s a REST call or an MCP client: a bearer token in the Authorization header.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API token in Settings → API tokens; the token is shown once as a plaintext string and then stored as a digest.\nnote: No other authentication schemes (apiKey, oauth2, http-basic, etc.) are described on the page.\ndocs: https://thinkernotes.com/docs/developers\n"
source_yaml_url: https://artifacts.apis.io/thinkernotes-com/authentication/thinkernotes-com-authentication.yml
summary_line: 1 scheme
tags:
- Knowledge Management
- Founders
- Productivity
- Software-as-a-Service
- Personal Knowledge Base
---
