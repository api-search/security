---
anonymous_access: false
api_key_in: []
api_specs:
- filename: kivohub-ai-health-controller-api-openapi.yml
  format: yaml
  label: KivoHub Health Controller API
  slug: kivohub-ai-health-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kivohub-ai/openapi/kivohub-ai-health-controller-api-openapi.yml
- filename: kivohub-ai-media-controller-api-openapi.yml
  format: yaml
  label: KivoHub Media Controller API
  slug: kivohub-ai-media-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kivohub-ai/openapi/kivohub-ai-media-controller-api-openapi.yml
- filename: kivohub-ai-mensagens-api-openapi.yml
  format: yaml
  label: KivoHub Mensagens API
  slug: kivohub-ai-mensagens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kivohub-ai/openapi/kivohub-ai-mensagens-api-openapi.yml
- filename: kivohub-ai-numeros-api-openapi.yml
  format: yaml
  label: KivoHub Números API
  slug: kivohub-ai-numeros-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kivohub-ai/openapi/kivohub-ai-numeros-api-openapi.yml
- filename: kivohub-ai-templates-api-openapi.yml
  format: yaml
  label: KivoHub Templates API
  slug: kivohub-ai-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kivohub-ai/openapi/kivohub-ai-templates-api-openapi.yml
- filename: kivohub-ai-webhooks-api-openapi.yml
  format: yaml
  label: KivoHub Webhooks API
  slug: kivohub-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kivohub-ai/openapi/kivohub-ai-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: KivoHub Authentication
name_suffix: Authentication
oauth_flows: []
overview: KivoHub secures its APIs with http and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: KivoHub
provider_slug: kivohub-ai
scheme_count: 3
schemes:
- bearerFormat: API Key
  description: API key no formato `wa_live_...` gerada no console (menu *API keys*).
  name: ApiKey
  scheme: bearer
  sources:
  - openapi/kivohub-ai-whatsapp-api-openapi.yml
  type: http
- applies_to: https://wa-mcp.kivohub.ai/mcp
  authorization_server: https://wa.kivohub.ai
  flow: authorization_code + PKCE (OAuth 2.1)
  name: WhatsApp MCP OAuth
  note: 'Alternatively Authorization: Bearer wa_live_... API key. Read-only and full (send) modes at sign-in.'
  resource: https://wa-mcp.kivohub.ai/mcp
  sources:
  - https://wa-mcp.kivohub.ai/.well-known/oauth-protected-resource
  - https://github.com/KivoHub/kivohub-whatsapp-plugin
  type: oauth2
- applies_to: https://mcp.kivohub.ai/mcp
  authorization_server: https://auth.kivohub.ai
  name: Assistants MCP OAuth
  note: Server also accepts an x-mcp-personal-token header per its 401 body.
  sources:
  - https://mcp.kivohub.ai/.well-known/oauth-protected-resource
  type: oauth2
slug: kivohub-ai-authentication
source_filename: kivohub-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/kivohub-ai-whatsapp-api-openapi.yml\n- https://kivohub.ai/api-whatsapp\n- https://github.com/KivoHub/kivohub-whatsapp-plugin\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: ApiKey\n  type: http\n  scheme: bearer\n  bearerFormat: API Key\n  description: API key no formato `wa_live_...` gerada no console (menu *API keys*).\n  sources:\n  - openapi/kivohub-ai-whatsapp-api-openapi.yml\n- name: WhatsApp MCP OAuth\n  type: oauth2\n  flow: authorization_code + PKCE (OAuth 2.1)\n  authorization_server: https://wa.kivohub.ai\n  resource: https://wa-mcp.kivohub.ai/mcp\n  applies_to: https://wa-mcp.kivohub.ai/mcp\n  note: 'Alternatively Authorization: Bearer wa_live_... API key. Read-only and full (send) modes at sign-in.'\n  sources:\n  - https://wa-mcp.kivohub.ai/.well-known/oauth-protected-resource\n  - https://github.com/KivoHub/kivohub-whatsapp-plugin\n- name: Assistants MCP OAuth\n  type: oauth2\n  authorization_server:\
  \ https://auth.kivohub.ai\n  applies_to: https://mcp.kivohub.ai/mcp\n  note: Server also accepts an x-mcp-personal-token header per its 401 body.\n  sources:\n  - https://mcp.kivohub.ai/.well-known/oauth-protected-resource\ndocs: https://kivohub.ai/api-whatsapp\nkey_prefix: wa_live_\n"
source_yaml_url: https://artifacts.apis.io/kivohub-ai/authentication/kivohub-ai-authentication.yml
summary_line: http/oauth2 · 3 schemes
tags:
- Company
- WhatsApp
- Messaging
- AI Agents
- MCP
- Legal Research
- Brazil
- Customer Service
- Chatbots
- Legislation
---
