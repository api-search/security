---
anonymous_access: false
api_key_in: []
api_specs:
- filename: melius-openapi-generated.yml
  format: yaml
  label: Melius API
  slug: melius-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/melius/openapi/_ae-authored/melius-openapi-generated.yml
auth_types: []
description: Authentication for Melius API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Melius Authentication
name_suffix: Authentication
oauth_flows: []
overview: Melius declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Melius
provider_slug: melius
scheme_count: 2
schemes:
- evidence: Every request authenticates with an API key passed as a bearer token, plus a header naming the team to act on.
  header: Authorization
  how_to_obtain: In the Melius app, go to **Team settings → Integrations** and create a key.
  location: header
  name: Authorization
  type: http-bearer
- evidence: '`x-team-id` selects which team a request acts on.'
  header: x-team-id
  how_to_obtain: In the Melius app, go to **Team settings → Integrations** and create a key.
  location: header
  name: x-team-id
  type: apiKey
slug: melius-authentication
source_filename: melius-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.melius.com/api/authentication.md
source_yaml: "generated: '2026-12-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.melius.com/api/authentication.md\nsources:\n- https://docs.melius.com/api/authentication.md\n- https://docs.melius.com/api-reference/apikey/create-an-api-key.md\n- https://docs.melius.com/api-reference/apikey/list-api-keys.md\n- https://docs.melius.com/api-reference/apikey/revoke-an-api-key.md\ndescription: Authentication for Melius API\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: Every request authenticates with an API key passed as a bearer token, plus a header naming the team to act on.\n  location: header\n  header: Authorization\n  how_to_obtain: In the Melius app, go to **Team settings → Integrations** and create a key.\n- type: apiKey\n  name: x-team-id\n  evidence: '`x-team-id` selects which team a request acts on.'\n  location: header\n  header: x-team-id\n  how_to_obtain: In the Melius app, go to **Team settings → Integrations** and create\
  \ a key.\nnote: No OAuth2 flows are documented for Melius.\ndocs: https://docs.melius.com/api/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/melius/authentication/melius-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Creative
- Marketing
- Platform
---
