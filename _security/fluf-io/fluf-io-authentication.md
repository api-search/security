---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fluf-io-openapi.yml
  format: yaml
  label: FLUF Developer API
  slug: fluf-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluf-io/openapi/fluf-io-openapi.yml
- filename: fluf-io-agentic-openapi.yml
  format: yaml
  label: FLUF Agentic Commerce API
  slug: fluf-agentic-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluf-io/openapi/fluf-io-agentic-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: FLUF Connect Authentication
name_suffix: Authentication
oauth_flows: []
overview: FLUF Connect secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: FLUF Connect
provider_slug: fluf-io
scheme_count: 2
schemes:
- acts_as: The seller account that created it ("Tokens act as the seller account that created them.")
  description: A FLUF Personal Access Token (`fluf_pat_…`).
  header_example: 'Authorization: Bearer fluf_pat_xxxxxxxxxxxx_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx'
  issuance: Created in FLUF Connect under More → Developers → API tokens; shown once.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/fluf-io-openapi.yml
  - https://fluf.io/developers/docs/rest-api/
  token_prefix: fluf_pat_
  type: http
- applies_to: https://fluf.io/wp-json/fc/mcp
  description: 'Hosted MCP server: "Auth: OAuth sign-in, or Authorization: Bearer fluf_pat_your_token". Clients that support OAuth (Claude, ChatGPT) discover it on their own. No scopes are documented.'
  name: MCP hosted server OAuth
  sources:
  - https://fluf.io/developers/docs/mcp/
  type: oauth2
slug: fluf-io-authentication
source_filename: fluf-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://fluf.io/developers/docs/rest-api/\ndocs: https://fluf.io/developers/docs/getting-started/\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: A FLUF Personal Access Token (`fluf_pat_…`).\n  token_prefix: fluf_pat_\n  header_example: 'Authorization: Bearer fluf_pat_xxxxxxxxxxxx_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx'\n  issuance: Created in FLUF Connect under More → Developers → API tokens; shown once.\n  acts_as: The seller account that created it (\"Tokens act as the seller account that created them.\")\n  sources:\n  - openapi/fluf-io-openapi.yml\n  - https://fluf.io/developers/docs/rest-api/\n- name: MCP hosted server OAuth\n  type: oauth2\n  applies_to: https://fluf.io/wp-json/fc/mcp\n  description: 'Hosted MCP server: \"Auth: OAuth sign-in, or Authorization: Bearer fluf_pat_your_token\". Clients that support OAuth (Claude, ChatGPT) discover it on their own.\
  \ No scopes are documented.'\n  sources:\n  - https://fluf.io/developers/docs/mcp/\nthird_party_access: 'There is no OAuth app flow for third parties for the REST API; each seller creates a token and gives it to your product (\"There''s no OAuth app flow for third parties.\").'\nerror_codes:\n- {status: 401, code: varies, meaning: 'Missing, malformed, revoked or expired token'}\n- {status: 403, code: no_active_subscription, meaning: 'The token is valid but the FLUF plan has lapsed. Don''t create a new token'}\n- {status: 403, code: api_read_only, meaning: 'The plan allows reads only (Free).'}\n- {status: 403, code: api_not_in_plan, meaning: \"The plan doesn't include this feature\"}\n"
source_yaml_url: https://artifacts.apis.io/fluf-io/authentication/fluf-io-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- Ecommerce
- Marketplaces
- Crosslisting
- Inventory Management
- Resale
- Webhooks
- MCP
---
