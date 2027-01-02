---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Typewise Authentication
name_suffix: Authentication
oauth_flows: []
overview: Typewise declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Typewise
provider_slug: typewise
scheme_count: 2
schemes:
- access: read only access to the Tickets API
  management: Only admins can create, rotate or delete keys.
  name: API key
  quote: An API key is scoped to one workspace and gives read only access to the Tickets API. Only admins can create, rotate or delete keys.
  scope: one workspace
  source: https://www.typewise.app/trust
  type: apiKey
- applies_to: '@typewise/chat-sdk against https://platform-api.typewise.app'
  bearerFormat: JWT (HS256)
  name: Chat SDK signed variables
  note: The SDK also requires a public clientId and optional workspaceId (allowed-domains check).
  quote: signedVariables is an HS256 JWT that your backend signs with the SDK auth secret from the Typewise platform settings.
  scheme: bearer
  source: https://www.npmjs.com/package/@typewise/chat-sdk
  type: http
slug: typewise-authentication
source_filename: typewise-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Typewise authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://www.typewise.app/trust\ndocs: https://docs.typewise.app/documentation/settings/api-keys\nsummary: Workspace-scoped API keys give read-only access to the Tickets API; the Chat SDK identifies end users with\n  an HS256 JWT signed by the customer backend.\nschemes:\n- name: API key\n  type: apiKey\n  scope: one workspace\n  access: read only access to the Tickets API\n  management: Only admins can create, rotate or delete keys.\n  quote: An API key is scoped to one workspace and gives read only access to the Tickets API. Only admins can create,\n    rotate or delete keys.\n  source: https://www.typewise.app/trust\n- name: Chat SDK signed variables\n  type: http\n  scheme: bearer\n  bearerFormat: JWT (HS256)\n  applies_to: '@typewise/chat-sdk against https://platform-api.typewise.app'\n  quote: signedVariables is an HS256 JWT that your backend signs with the SDK auth secret from the Typewise\
  \ platform\n    settings.\n  source: https://www.npmjs.com/package/@typewise/chat-sdk\n  note: The SDK also requires a public clientId and optional workspaceId (allowed-domains check).\n"
source_yaml_url: https://artifacts.apis.io/typewise/authentication/typewise-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Customer Service
- AI Agents
- Help Desk
- Chat
- Conversational AI
---
