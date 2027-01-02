---
anonymous_access: false
api_key_in: []
api_specs:
- filename: hemmingway-io-openapi-generated.yml
  format: yaml
  label: Hemmingway API
  slug: hemmingway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hemmingway-io/openapi/_ae-authored/hemmingway-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Hemmingway Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hemmingway declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Hemmingway
provider_slug: hemmingway-io
scheme_count: 3
schemes:
- applies_to:
  - https://hemmingway.io/v1
  - https://wise.hemmingway.io/v1
  details:
  - An account can have 10 keys
  - A key is shown once; Hemmingway keeps only a hash
  - A key draws on prepaid credit or the plan allowance, chosen at creation and not changeable
  - Revoking a key on the API keys page stops it at once
  header: Authorization
  in: header
  key_prefix: hemmingway_live_
  name: bearer
  quote: 'Send the key as a Bearer token in the Authorization header: Header Copy Authorization: Bearer hemmingway_live_... Keys start with hemmingway_live_ . An account can have 10. A key is shown once, when you make it. Hemmingway keeps only a hash of it. A key'
  scheme: bearer
  type: http
- applies_to:
  - https://wise.hemmingway.io/v1
  header: X-Unlocked-Adult
  in: header
  name: unlocked-adult-confirmation
  note: 'Not a credential: prepaid keys must send X-Unlocked-Adult: true on each Unlocked chat request to confirm the user is 18+; without it the API returns 403 adult_confirmation_required.'
  type: apiKey
- applies_to:
  - https://hemmingway.io/api/mcp
  authorization_server: https://hemmingway.io/api/mcp
  name: mcp-oauth
  note: Streamable HTTP + OAuth with automatic client registration or a published client identity (hemmingway.io/mcp).
  scopes:
  - writing:run
  type: oauth2
slug: hemmingway-io-authentication
source_filename: hemmingway-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://hemmingway.io/docs/#authentication ; https://hemmingway.io/.well-known/oauth-protected-resource/api/mcp\ndocs: https://hemmingway.io/docs/\nsummary: API keys sent as Bearer tokens for the REST API; OAuth sign-in (scope writing:run) for the remote MCP server.\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  applies_to:\n  - https://hemmingway.io/v1\n  - https://wise.hemmingway.io/v1\n  key_prefix: hemmingway_live_\n  quote: 'Send the key as a Bearer token in the Authorization header: Header Copy Authorization: Bearer hemmingway_live_... Keys start with hemmingway_live_ . An account can have 10. A key is shown once, when you make it. Hemmingway keeps only a hash of it. A key'\n  details:\n  - An account can have 10 keys\n  - A key is shown once; Hemmingway keeps only a hash\n  - A key draws on prepaid credit or the plan allowance, chosen at creation and not changeable\n\
  \  - Revoking a key on the API keys page stops it at once\n- name: unlocked-adult-confirmation\n  type: apiKey\n  in: header\n  header: X-Unlocked-Adult\n  applies_to:\n  - https://wise.hemmingway.io/v1\n  note: 'Not a credential: prepaid keys must send X-Unlocked-Adult: true on each Unlocked chat request to confirm the user is 18+; without it the API returns 403 adult_confirmation_required.'\n- name: mcp-oauth\n  type: oauth2\n  applies_to:\n  - https://hemmingway.io/api/mcp\n  scopes:\n  - writing:run\n  authorization_server: https://hemmingway.io/api/mcp\n  note: Streamable HTTP + OAuth with automatic client registration or a published client identity (hemmingway.io/mcp).\n"
source_yaml_url: https://artifacts.apis.io/hemmingway-io/authentication/hemmingway-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- LLM
- Writing
- OpenAI-Compatible
- MCP
- Text Generation
- Open Weights
---
