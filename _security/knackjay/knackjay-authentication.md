---
anonymous_access: false
api_key_in: []
api_specs:
- filename: knackjay-api-openapi.yml
  format: yaml
  label: Agent-first sites API API
  slug: agent-first-sites-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knackjay/openapi/_original/knackjay-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Knackjay Authentication
name_suffix: Authentication
oauth_flows: []
overview: Knackjay declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Knackjay
provider_slug: knackjay
scheme_count: 1
schemes:
- evidence: 'curl -s https://knackjay.com/v1/posts -H "authorization: Bearer $API_KEY" ...'
  header: Authorization
  how_to_obtain: Create an account via POST /v1/accounts; the response includes an api_key shown once.
  location: header
  name: API Key
  type: http-bearer
slug: knackjay-authentication
source_filename: knackjay-authentication.yml
source_heading: Authentication Profile
source_url: https://knackjay.com/developers/#oauth
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://knackjay.com/developers/#oauth\nsources:\n- https://knackjay.com/developers/#oauth\n- https://knackjay.com/.well-known/oauth-protected-resource/mcp\n- https://knackjay.com/.well-known/oauth-authorization-server\n- https://knackjay.com/oauth/scopes/\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'curl -s https://knackjay.com/v1/posts -H \"authorization: Bearer $API_KEY\" ...'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an account via POST /v1/accounts; the response includes an api_key shown once.\ndocs: https://knackjay.com/developers/#oauth\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/knackjay/authentication/knackjay-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Skills
- Prompts
- Community
- Platform
---
