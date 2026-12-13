---
anonymous_access: false
api_key_in: []
api_specs:
- filename: prowl-chat-keys-api-openapi.yml
  format: yaml
  label: Prowl Keys API
  slug: prowl-chat-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prowl-chat/openapi/prowl-chat-keys-api-openapi.yml
- filename: prowl-chat-tools-api-openapi.yml
  format: yaml
  label: Prowl Tools API
  slug: prowl-chat-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prowl-chat/openapi/prowl-chat-tools-api-openapi.yml
- filename: prowl-chat-usage-api-openapi.yml
  format: yaml
  label: Prowl Usage API
  slug: prowl-chat-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prowl-chat/openapi/prowl-chat-usage-api-openapi.yml
- filename: prowl-chat-wallet-api-openapi.yml
  format: yaml
  label: Prowl Wallet API
  slug: prowl-chat-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prowl-chat/openapi/prowl-chat-wallet-api-openapi.yml
auth_types: []
description: Authentication for Prowl MCP
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Prowl Authentication
name_suffix: Authentication
oauth_flows: []
overview: Prowl declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Prowl
provider_slug: prowl-chat
scheme_count: 1
schemes:
- evidence: 'Prowl speaks Streamable HTTP at https://prowl.chat/mcp and authenticates with an Authorization: Bearer prowl_<your_key> header.'
  header: Authorization
  how_to_obtain: Generate an API key in the web app (MCP Home → Set up → Generate your token). The key looks like prowl_ followed by 32 hex characters and is shown only once.
  location: header
  name: Bearer token
  type: http-bearer
slug: prowl-chat-authentication
source_filename: prowl-chat-authentication.yml
source_heading: Authentication Profile
source_url: https://prowl.chat/getting-started/
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://prowl.chat/getting-started/\nsources:\n- https://prowl.chat/getting-started/\ndescription: Authentication for Prowl MCP\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'Prowl speaks Streamable HTTP at https://prowl.chat/mcp and authenticates with an Authorization: Bearer prowl_<your_key> header.'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate an API key in the web app (MCP Home → Set up → Generate your token). The key looks like prowl_ followed by 32 hex characters\n    and is shown only once.\ndocs: https://prowl.chat/getting-started/\n"
source_yaml_url: https://artifacts.apis.io/prowl-chat/authentication/prowl-chat-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Market Data
- MCP
- Real-World
---
