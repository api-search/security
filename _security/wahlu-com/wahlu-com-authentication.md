---
anonymous_access: false
api_key_in: []
api_specs:
- filename: wahlu-com-openapi-generated.yml
  format: yaml
  label: Wahlu API
  slug: wahlu-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wahlu-com/openapi/_ae-authored/wahlu-com-openapi-generated.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Wahlu Authentication
name_suffix: Authentication
oauth_flows: []
overview: Wahlu declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Wahlu
provider_slug: wahlu-com
scheme_count: 1
schemes:
- evidence: Send the key as a Bearer token on every authenticated request.
  header: Authorization
  how_to_obtain: Create an API key in Settings → API Keys, then use the key prefixed with "wahlu_live_" as the Bearer token.
  location: header
  name: Bearer
  type: http-bearer
slug: wahlu-com-authentication
source_filename: wahlu-com-authentication.yml
source_heading: Authentication Profile
source_url: https://wahlu.com/docs/authentication
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://wahlu.com/docs/authentication\nsources:\n- https://wahlu.com/docs/authentication\n- https://wahlu.com/help/developers/wahlu-api\n- https://wahlu.com/help/getting-started\n- https://wahlu.com/help/getting-started/create-your-account\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Send the key as a Bearer token on every authenticated request.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in Settings → API Keys, then use the key prefixed with \"wahlu_live_\" as the Bearer token.\ndocs: https://wahlu.com/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/wahlu-com/authentication/wahlu-com-authentication.yml
summary_line: 1 scheme
tags:
- Scheduling
- Automation
- AI Agents
- Link-in-bio
---
