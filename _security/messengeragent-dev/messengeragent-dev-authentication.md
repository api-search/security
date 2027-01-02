---
anonymous_access: false
api_key_in: []
api_specs:
- filename: messengeragent-dev-account-setup-api-openapi.yml
  format: yaml
  label: Agent Messenger Account setup API
  slug: messengeragent-dev-account-setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messengeragent-dev/openapi/messengeragent-dev-account-setup-api-openapi.yml
- filename: messengeragent-dev-accounts-api-openapi.yml
  format: yaml
  label: Agent Messenger Accounts API
  slug: messengeragent-dev-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messengeragent-dev/openapi/messengeragent-dev-accounts-api-openapi.yml
- filename: messengeragent-dev-contacts-api-openapi.yml
  format: yaml
  label: Agent Messenger Contacts API
  slug: messengeragent-dev-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messengeragent-dev/openapi/messengeragent-dev-contacts-api-openapi.yml
- filename: messengeragent-dev-conversations-api-openapi.yml
  format: yaml
  label: Agent Messenger Conversations API
  slug: messengeragent-dev-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messengeragent-dev/openapi/messengeragent-dev-conversations-api-openapi.yml
- filename: messengeragent-dev-embedding-api-openapi.yml
  format: yaml
  label: Agent Messenger Embedding API
  slug: messengeragent-dev-embedding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messengeragent-dev/openapi/messengeragent-dev-embedding-api-openapi.yml
- filename: messengeragent-dev-messages-api-openapi.yml
  format: yaml
  label: Agent Messenger Messages API
  slug: messengeragent-dev-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messengeragent-dev/openapi/messengeragent-dev-messages-api-openapi.yml
- filename: messengeragent-dev-webhooks-api-openapi.yml
  format: yaml
  label: Agent Messenger Webhooks API
  slug: messengeragent-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messengeragent-dev/openapi/messengeragent-dev-webhooks-api-openapi.yml
auth_types: []
description: The REST API (https://messengeragent.dev/api/v1) takes an API key as a Bearer token (or X-API-Key header); keys start with amk_ and carry read / send / embed / accounts permissions. The remote MCP server (https://mcp.messengeragent.dev/mcp) uses OAuth 2.1 with PKCE and has no API key.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Agent Messenger Authentication
name_suffix: Authentication
oauth_flows: []
overview: Agent Messenger declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Agent Messenger
provider_slug: messengeragent-dev
scheme_count: 2
schemes:
- alternate_header: X-API-Key
  applies_to: REST API https://messengeragent.dev/api/v1
  bearer_format: amk_…
  evidence: 'Send your key in the Authorization header ( X-API-Key: amk_… works too). Keys start with amk_ .'
  guidance: Keep it on a server — never in a browser or a mobile app.
  how_to_obtain: Create an API key on the API page. It's shown once — copy it somewhere safe.
  name: ApiKey
  permissions:
  - read
  - send
  - embed
  - accounts
  scheme: bearer
  storage: We store only a fingerprint, so a lost key can't be recovered — revoke it and create another.
  type: http
- applies_to: MCP server https://mcp.messengeragent.dev/mcp
  evidence: This server supports OAuth 2.1 with PKCE and Client ID Metadata Documents, with Dynamic Client Registration as a fallback — so most MCP clients can connect without anything being pre-registered here first.
  flows:
  - authorization_code
  how_to_obtain: Add a custom or remote server with the address https://mcp.messengeragent.dev/mcp and choose OAuth authentication; then sign in with your email/password, Google or Apple and approve access.
  name: OAuth 2.1 with PKCE
  scopes:
  - Read
  - Manage
  - Send
  type: oauth2
slug: messengeragent-dev-authentication
source_filename: messengeragent-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://messengeragent.dev/api-docs
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://messengeragent.dev/api-docs\nsources:\n- https://messengeragent.dev/api-docs\n- https://messengeragent.dev/agents\ndescription: The REST API (https://messengeragent.dev/api/v1) takes an API key as a Bearer token (or X-API-Key header); keys start with amk_\n  and carry read / send / embed / accounts permissions. The remote MCP server (https://mcp.messengeragent.dev/mcp) uses OAuth 2.1 with PKCE\n  and has no API key.\nschemes:\n- type: http\n  scheme: bearer\n  name: ApiKey\n  applies_to: REST API https://messengeragent.dev/api/v1\n  bearer_format: amk_…\n  evidence: 'Send your key in the Authorization header ( X-API-Key: amk_… works too). Keys start with amk_ .'\n  alternate_header: X-API-Key\n  how_to_obtain: Create an API key on the API page. It's shown once — copy it somewhere safe.\n  storage: We store only a fingerprint, so a lost key can't be recovered — revoke it and create another.\n  permissions: [read, send,\
  \ embed, accounts]\n  guidance: Keep it on a server — never in a browser or a mobile app.\n- type: oauth2\n  name: OAuth 2.1 with PKCE\n  applies_to: MCP server https://mcp.messengeragent.dev/mcp\n  evidence: This server supports OAuth 2.1 with PKCE and Client ID Metadata Documents, with Dynamic Client Registration as a fallback — so most\n    MCP clients can connect without anything being pre-registered here first.\n  flows:\n  - authorization_code\n  scopes: [Read, Manage, Send]\n  how_to_obtain: Add a custom or remote server with the address https://mcp.messengeragent.dev/mcp and choose OAuth authentication; then sign\n    in with your email/password, Google or Apple and approve access.\ndocs: https://messengeragent.dev/api-docs\n"
source_yaml_url: https://artifacts.apis.io/messengeragent-dev/authentication/messengeragent-dev-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Messaging
- WhatsApp
- Telegram
- LinkedIn
- Facebook Messenger
- MCP
- AI Agents
- Chat
---
