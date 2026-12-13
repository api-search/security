---
anonymous_access: false
api_key_in: []
api_specs:
- filename: whatsmcp-com-accounts-api-openapi.yml
  format: yaml
  label: WhatsMCP Accounts API
  slug: whatsmcp-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatsmcp-com/openapi/whatsmcp-com-accounts-api-openapi.yml
- filename: whatsmcp-com-chats-api-openapi.yml
  format: yaml
  label: WhatsMCP Chats API
  slug: whatsmcp-com-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatsmcp-com/openapi/whatsmcp-com-chats-api-openapi.yml
- filename: whatsmcp-com-contacts-api-openapi.yml
  format: yaml
  label: WhatsMCP Contacts API
  slug: whatsmcp-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatsmcp-com/openapi/whatsmcp-com-contacts-api-openapi.yml
- filename: whatsmcp-com-messages-api-openapi.yml
  format: yaml
  label: WhatsMCP Messages API
  slug: whatsmcp-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatsmcp-com/openapi/whatsmcp-com-messages-api-openapi.yml
- filename: whatsmcp-com-templates-api-openapi.yml
  format: yaml
  label: WhatsMCP Templates API
  slug: whatsmcp-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatsmcp-com/openapi/whatsmcp-com-templates-api-openapi.yml
- filename: whatsmcp-com-webhook-api-openapi.yml
  format: yaml
  label: WhatsMCP Webhook API
  slug: whatsmcp-com-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatsmcp-com/openapi/whatsmcp-com-webhook-api-openapi.yml
auth_types: []
description: WhatsMCP supports OAuth 2.1 authorization‑code flow and API‑key authentication for its MCP endpoint.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: WhatsMCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: WhatsMCP declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: WhatsMCP
provider_slug: whatsmcp-com
scheme_count: 2
schemes:
- evidence: OAuth is the only way in here. ChatGPT's dialog has no field for a custom header, so the API-key route other clients can use doesn't apply.
  flows:
  - authorization_code
  how_to_obtain: Sign in to the WhatsMCP console when prompted; the OAuth flow redirects to the console for approval and returns a scoped token.
  name: WhatsMCP OAuth
  type: oauth2
- evidence: Prefer a key? Set Authentication to None and add a request header named `x-api-key` whose value is your key, pasted on its own — no `Bearer ` in front.
  header: Authorization
  how_to_obtain: Open Console → API keys → Create key; the key is shown once and can be copied.
  location: header
  name: WhatsMCP API key
  type: apiKey
slug: whatsmcp-com-authentication
source_filename: whatsmcp-com-authentication.yml
source_heading: Authentication Profile
source_url: https://whatsmcp.com/blog/connect-whatsapp-to-pipedrive.md
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://whatsmcp.com/blog/connect-whatsapp-to-pipedrive.md\nsources:\n- https://whatsmcp.com/blog/connect-whatsapp-to-pipedrive.md\n- https://whatsmcp.com/blog/connect-whatsmcp-to-claude.md\n- https://whatsmcp.com/blog/connect-whatsmcp-to-chatgpt.md\n- https://whatsmcp.com/blog/connect-whatsmcp-to-grok.md\ndescription: WhatsMCP supports OAuth 2.1 authorization‑code flow and API‑key authentication for its MCP endpoint.\nschemes:\n- type: oauth2\n  name: WhatsMCP OAuth\n  evidence: OAuth is the only way in here. ChatGPT's dialog has no field for a custom header, so the API-key route other clients can use doesn't\n    apply.\n  flows:\n  - authorization_code\n  how_to_obtain: Sign in to the WhatsMCP console when prompted; the OAuth flow redirects to the console for approval and returns a scoped token.\n- type: apiKey\n  name: WhatsMCP API key\n  evidence: Prefer a key? Set Authentication\
  \ to None and add a request header named `x-api-key` whose value is your key, pasted on its own — no\n    `Bearer ` in front.\n  location: header\n  header: Authorization\n  how_to_obtain: Open Console → API keys → Create key; the key is shown once and can be copied.\ndocs: https://whatsmcp.com/blog/connect-whatsapp-to-pipedrive.md\n"
source_yaml_url: https://artifacts.apis.io/whatsmcp-com/authentication/whatsmcp-com-authentication.yml
summary_line: 2 schemes
tags:
- WhatsApp
- AI Agents
- SIP Trunking
- Business-API
- Messaging Integration
- Phone systems
- Developer Tools
---
