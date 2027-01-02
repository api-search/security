---
anonymous_access: true
api_key_in:
- header
api_specs:
- filename: zowie-chatbot-api-openapi.yml
  format: yaml
  label: Zowie Chatbot API
  slug: zowie-chatbot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-chatbot-api-openapi.yml
- filename: zowie-config-mirror-api-openapi.yml
  format: yaml
  label: Zowie Config Mirror API
  slug: zowie-config-mirror-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-config-mirror-api-openapi.yml
- filename: zowie-conversation-context-api-openapi.yml
  format: yaml
  label: Zowie Conversation Context API
  slug: zowie-conversation-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-conversation-context-api-openapi.yml
- filename: zowie-crm-api-openapi.yml
  format: yaml
  label: Zowie CRM API
  slug: zowie-crm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-crm-api-openapi.yml
- filename: zowie-genai-search-api-openapi.yml
  format: yaml
  label: Zowie Genai Search API
  slug: zowie-genai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-genai-search-api-openapi.yml
- filename: zowie-import-api-openapi.yml
  format: yaml
  label: Zowie Import API
  slug: zowie-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-import-api-openapi.yml
- filename: zowie-inbox-api-openapi.yml
  format: yaml
  label: Zowie Inbox API
  slug: zowie-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-inbox-api-openapi.yml
- filename: zowie-interactions-api-openapi.yml
  format: yaml
  label: Zowie Interactions API
  slug: zowie-interactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-interactions-api-openapi.yml
- filename: zowie-knowledge-base-api-openapi.yml
  format: yaml
  label: Zowie Knowledge Base API
  slug: zowie-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-knowledge-base-api-openapi.yml
- filename: zowie-outbound-calls-api-openapi.yml
  format: yaml
  label: Zowie Outbound Calls API
  slug: zowie-outbound-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-outbound-calls-api-openapi.yml
- filename: zowie-sales-skills-api-openapi.yml
  format: yaml
  label: Zowie Sales Skills API
  slug: zowie-sales-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-sales-skills-api-openapi.yml
- filename: zowie-saml-api-openapi.yml
  format: yaml
  label: Zowie SAML API
  slug: zowie-saml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-saml-api-openapi.yml
- filename: zowie-sms-api-openapi.yml
  format: yaml
  label: Zowie Sms API
  slug: zowie-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-sms-api-openapi.yml
- filename: zowie-tr-api-openapi.yml
  format: yaml
  label: Zowie Tr API
  slug: zowie-tr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-tr-api-openapi.yml
- filename: zowie-user-management-api-openapi.yml
  format: yaml
  label: Zowie User Management API
  slug: zowie-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-user-management-api-openapi.yml
- filename: zowie-whatsapp-api-openapi.yml
  format: yaml
  label: Zowie WhatsApp API
  slug: zowie-whatsapp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-whatsapp-api-openapi.yml
auth_types:
- apiKey
- oauth2
- jwt
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Zowie Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zowie secures its APIs with apiKey, oauth2, and jwt across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Zowie
provider_slug: zowie
scheme_count: 4
schemes:
- description: API key associated with your environment
  in: header
  name: apiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/zowie-api-openapi.yml
  surface: Zowie API (https://eu1.api.getzowie.com/v1, https://us1.api.getzowie.com/v1)
  type: apiKey
- description: The MCP client opens a browser sign-in with the user's own Zowie account ("This uses OAuth, the standard 'sign in with your account' flow"), then a consent screen where the user ticks scopes. The token carries only the ticked scopes. Docs state no OAuth Client ID or Client Secret is used ("Zowie does not use them"), and an EU account cannot authorize the US server.
  name: mcpOAuth
  scopes_ref: scopes/zowie-scopes.yml
  sources:
  - https://docs.zowie.ai/docs/zowie-mcp-connect.md
  - https://docs.zowie.ai/docs/zowie-mcp-permissions.md
  surface: Zowie MCP server (https://eu1-mcp.api.getzowie.com/mcp, https://us1-mcp.api.getzowie.com/mcp)
  type: oauth2
- bearerFormat: JWT
  description: Logged-in end customers are identified with a JWT signed by the customer's backend (private key or secret) and passed in the `externalAccessToken` option of `init`. The `sub` claim identifies the conversation; `exp` is optional and Zowie rejects expired tokens. Without a token the conversation is anonymous.
  name: conversationSdkJwt
  scheme: bearer
  sources:
  - https://docs.zowie.ai/docs/conversation-sdk-authentication.md
  surface: Conversation SDK (web widget, embedded, Android, iOS, React Native, Flutter)
  type: http
- description: 'The tracking spec declares `security: [{}]` (no authentication); callers maintain their own sessionId.'
  name: ecommerceTracking
  sources:
  - openapi/zowie-ecommerce-tracking-waw-region-api-openapi.yml
  - https://docs.zowie.ai/reference/getting-started-with-your-api.md
  surface: Zowie Ecommerce Tracking API (https://waw.chat.getzowie.com)
  type: none
slug: zowie-authentication
source_filename: zowie-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: searched\nsource:\n- https://docs.zowie.ai/docs/zowie-mcp-connect.md\n- https://docs.zowie.ai/docs/zowie-mcp-permissions.md\n- https://docs.zowie.ai/docs/conversation-sdk-authentication.md\ndocs: https://docs.zowie.ai/docs/zowie-mcp-connect.md\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  - jwt\n  api_key_in:\n  - header\nschemes:\n- name: apiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: API key associated with your environment\n  surface: Zowie API (https://eu1.api.getzowie.com/v1, https://us1.api.getzowie.com/v1)\n  sources:\n  - openapi/zowie-api-openapi.yml\n- name: mcpOAuth\n  type: oauth2\n  surface: Zowie MCP server (https://eu1-mcp.api.getzowie.com/mcp, https://us1-mcp.api.getzowie.com/mcp)\n  description: >-\n    The MCP client opens a browser sign-in with the user's own Zowie account (\"This uses OAuth, the standard\n    'sign in with your account' flow\"), then a consent screen where the user ticks\
  \ scopes. The token carries only\n    the ticked scopes. Docs state no OAuth Client ID or Client Secret is used (\"Zowie does not use them\"), and an\n    EU account cannot authorize the US server.\n  scopes_ref: scopes/zowie-scopes.yml\n  sources:\n  - https://docs.zowie.ai/docs/zowie-mcp-connect.md\n  - https://docs.zowie.ai/docs/zowie-mcp-permissions.md\n- name: conversationSdkJwt\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  surface: Conversation SDK (web widget, embedded, Android, iOS, React Native, Flutter)\n  description: >-\n    Logged-in end customers are identified with a JWT signed by the customer's backend (private key or secret)\n    and passed in the `externalAccessToken` option of `init`. The `sub` claim identifies the conversation; `exp`\n    is optional and Zowie rejects expired tokens. Without a token the conversation is anonymous.\n  sources:\n  - https://docs.zowie.ai/docs/conversation-sdk-authentication.md\n- name: ecommerceTracking\n  type: none\n  surface:\
  \ Zowie Ecommerce Tracking API (https://waw.chat.getzowie.com)\n  description: 'The tracking spec declares `security: [{}]` (no authentication); callers maintain their own sessionId.'\n  sources:\n  - openapi/zowie-ecommerce-tracking-waw-region-api-openapi.yml\n  - https://docs.zowie.ai/reference/getting-started-with-your-api.md\n"
source_yaml_url: https://artifacts.apis.io/zowie/authentication/zowie-authentication.yml
summary_line: apiKey/oauth2/jwt · 4 schemes
tags:
- Company
- Customer Service
- Artificial Intelligence
- AI Agents
- Chatbots
- E-Commerce
---
