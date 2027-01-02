---
anonymous_access: false
api_key_in: []
api_specs:
- filename: askbeam-io-agents-api-openapi.yml
  format: yaml
  label: Beam Agents API
  slug: askbeam-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askbeam-io/openapi/askbeam-io-agents-api-openapi.yml
- filename: askbeam-io-chat-api-openapi.yml
  format: yaml
  label: Beam Chat API
  slug: askbeam-io-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askbeam-io/openapi/askbeam-io-chat-api-openapi.yml
- filename: askbeam-io-embeddings-api-openapi.yml
  format: yaml
  label: Beam Embeddings API
  slug: askbeam-io-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askbeam-io/openapi/askbeam-io-embeddings-api-openapi.yml
- filename: askbeam-io-knowledge-api-openapi.yml
  format: yaml
  label: Beam Knowledge API
  slug: askbeam-io-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askbeam-io/openapi/askbeam-io-knowledge-api-openapi.yml
- filename: askbeam-io-me-api-openapi.yml
  format: yaml
  label: Beam Me API
  slug: askbeam-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askbeam-io/openapi/askbeam-io-me-api-openapi.yml
- filename: askbeam-io-skills-api-openapi.yml
  format: yaml
  label: Beam Skills API
  slug: askbeam-io-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askbeam-io/openapi/askbeam-io-skills-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Beam Authentication
name_suffix: Authentication
oauth_flows: []
overview: Beam secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Beam
provider_slug: askbeam-io
scheme_count: 2
schemes:
- description: 'A workspace API key (beam_…). A key holds every scope or only some of these; each operation''s `security` names the one it needs:

    - `agents`: List, read, create and publish agents (/v1/agents…). Running one needs `chat`.

    - `chat`: Chat with the workspace''s models (/v1/chat, /v1/chat/completions, POST /v1/agents/{id}/messages).

    - `embeddings`: Embed text (POST /v1/embeddings).

    - `knowledge`: Search '
  issuance: A workspace admin creates keys in Settings, API keys, either for agents and chat only (what MCP clients need) or with full API access. Every call is attributed in the audit log.
  key_prefix: beam_
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/askbeam-io-openapi.yml
  type: http
- applies_to: https://askbeam.io/mcp
  flows:
    authorizationCode:
      authorizationUrl: https://askbeam.io/app/oauth/authorize
      scopes:
      - read
      - act
      - offline_access
      tokenUrl: https://askbeam.io/api/oauth/token
  name: mcp-oauth
  pkce: S256
  registration_endpoint: https://askbeam.io/api/oauth/register
  sources:
  - https://askbeam.io/.well-known/oauth-authorization-server
  type: oauth2
slug: askbeam-io-authentication
source_filename: askbeam-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/askbeam-io-openapi.yml\n- https://askbeam.io/api\n- https://askbeam.io/docs\n- https://askbeam.io/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'A workspace API key (beam_…). A key holds every scope or only some of these; each operation''s `security` names the one it needs:\n\n    - `agents`: List, read, create and publish agents (/v1/agents…). Running one needs `chat`.\n\n    - `chat`: Chat with the workspace''s models (/v1/chat, /v1/chat/completions, POST /v1/agents/{id}/messages).\n\n    - `embeddings`: Embed text (POST /v1/embeddings).\n\n    - `knowledge`: Search '\n  sources:\n  - openapi/askbeam-io-openapi.yml\n  key_prefix: beam_\n  issuance: A workspace admin creates keys in Settings, API keys, either for agents and chat only (what MCP clients need) or with full API access. Every call is attributed\
  \ in the audit log.\n- name: mcp-oauth\n  type: oauth2\n  applies_to: https://askbeam.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://askbeam.io/app/oauth/authorize\n      tokenUrl: https://askbeam.io/api/oauth/token\n      scopes:\n      - read\n      - act\n      - offline_access\n  pkce: S256\n  registration_endpoint: https://askbeam.io/api/oauth/register\n  sources:\n  - https://askbeam.io/.well-known/oauth-authorization-server\ndocs: https://askbeam.io/api\n"
source_yaml_url: https://artifacts.apis.io/askbeam-io/authentication/askbeam-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Artificial Intelligence
- AI Agents
- Chat
- Knowledge Management
- MCP
- Workflows
- Embeddings
- Enterprise Search
---
