---
anonymous_access: false
api_key_in: []
api_specs:
- filename: roma-agents-api-openapi.yml
  format: yaml
  label: Roma Agents API
  slug: roma-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-agents-api-openapi.yml
- filename: roma-automations-api-openapi.yml
  format: yaml
  label: Roma Automations API
  slug: roma-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-automations-api-openapi.yml
- filename: roma-chats-api-openapi.yml
  format: yaml
  label: Roma Chats API
  slug: roma-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-chats-api-openapi.yml
- filename: roma-context-api-openapi.yml
  format: yaml
  label: Roma Context API
  slug: roma-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-context-api-openapi.yml
- filename: roma-items-api-openapi.yml
  format: yaml
  label: Roma Items API
  slug: roma-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-items-api-openapi.yml
- filename: roma-lists-api-openapi.yml
  format: yaml
  label: Roma Lists API
  slug: roma-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-lists-api-openapi.yml
- filename: roma-memory-api-openapi.yml
  format: yaml
  label: Roma Memory API
  slug: roma-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-memory-api-openapi.yml
- filename: roma-search-api-openapi.yml
  format: yaml
  label: Roma Search API
  slug: roma-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-search-api-openapi.yml
- filename: roma-sharing-api-openapi.yml
  format: yaml
  label: Roma Sharing API
  slug: roma-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-sharing-api-openapi.yml
- filename: roma-trash-api-openapi.yml
  format: yaml
  label: Roma Trash API
  slug: roma-trash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-trash-api-openapi.yml
- filename: roma-triggers-api-openapi.yml
  format: yaml
  label: Roma Triggers API
  slug: roma-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-triggers-api-openapi.yml
auth_types: []
description: 'Roma supports two authentication methods: OAuth 2.1 (authorization‑code flow with PKCE) and API keys used as bearer tokens.'
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Roma Authentication
name_suffix: Authentication
oauth_flows: []
overview: Roma declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Roma
provider_slug: roma
scheme_count: 2
schemes:
- evidence: Roma's MCP server accepts two kinds of bearer token on the same endpoint. - **OAuth 2.1**, the default and what every client with a browser uses.
  flows:
  - authorization_code
  how_to_obtain: The client discovers the authorization server via the protected‑resource metadata, registers dynamically, and runs the authorization‑code flow with PKCE; the person signs in in a browser and approves the request.
  name: OAuth 2.1
  type: oauth2
- evidence: 'A key is for the client that cannot open a browser. It is created in Roma (Settings, then Connections, at the bottom), shown once, and sent on every call as a bearer token:'
  header: 'Authorization: Bearer roma_…'
  how_to_obtain: Create a key in Roma under Settings → Connections; the key starts with `roma_` and is 48 characters long.
  location: header
  name: API key
  type: http-bearer
slug: roma-authentication
source_filename: roma-authentication.yml
source_heading: Authentication Profile
source_url: https://roma.app/learn/api-keys.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://roma.app/learn/api-keys.md\nsources:\n- https://roma.app/learn/api-keys.md\n- https://roma.app/developers/authentication.md\n- https://roma.app/developers/authentication\ndescription: 'Roma supports two authentication methods: OAuth 2.1 (authorization‑code flow with PKCE) and API keys used as bearer tokens.'\nschemes:\n- type: oauth2\n  name: OAuth 2.1\n  evidence: Roma's MCP server accepts two kinds of bearer token on the same endpoint. - **OAuth 2.1**, the default and what every client with\n    a browser uses.\n  flows:\n  - authorization_code\n  how_to_obtain: The client discovers the authorization server via the protected‑resource metadata, registers dynamically, and runs the authorization‑code\n    flow with PKCE; the person signs in in a browser and approves the request.\n- type: http-bearer\n  name: API key\n  evidence: 'A key is for the client that cannot open a\
  \ browser. It is created in Roma (Settings, then Connections, at the bottom), shown once,\n    and sent on every call as a bearer token:'\n  location: header\n  header: 'Authorization: Bearer roma_…'\n  how_to_obtain: Create a key in Roma under Settings → Connections; the key starts with `roma_` and is 48 characters long.\ndocs: https://roma.app/learn/api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/roma/authentication/roma-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Productivity
- Task Management
- AI Agents
- MCP
- Automation
- Notes
- Webhook
---
