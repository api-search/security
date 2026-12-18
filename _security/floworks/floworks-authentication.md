---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Floworks AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Floworks AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Floworks AI
provider_slug: floworks
scheme_count: 1
schemes:
- applies_to:
  - https://agentjessemcp-backend.floworks.ai/mcp
  - https://agentjesse-backend.floworks.ai/api/v1
  description: 'Agent Jesse API key sent as "Authorization: Bearer $JESSE_API_KEY". Create it in the app under Settings → API Keys; the key starts with jsk_prod_.'
  evidence:
  - quote: 'Your API key: Settings → API Keys → copy the key starting with jsk_prod_'
    url: https://docs.floworks.ai/jesse/mcp
  - quote: In n8n, create a credential of type HTTP Bearer Auth and paste your API key as the token.
    url: https://docs.floworks.ai/jesse/n8n
  key_prefix: jsk_prod_
  name: bearerApiKey
  scheme: bearer
  type: http
slug: floworks-authentication
source_filename: floworks-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://docs.floworks.ai/jesse/mcp\ndocs: https://docs.floworks.ai/jesse/mcp\nname: Floworks authentication\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  description: 'Agent Jesse API key sent as \"Authorization: Bearer $JESSE_API_KEY\". Create it in the app under Settings → API Keys; the key starts with jsk_prod_.'\n  key_prefix: jsk_prod_\n  applies_to:\n  - https://agentjessemcp-backend.floworks.ai/mcp\n  - https://agentjesse-backend.floworks.ai/api/v1\n  evidence:\n  - url: https://docs.floworks.ai/jesse/mcp\n    quote: 'Your API key: Settings → API Keys → copy the key starting with jsk_prod_'\n  - url: https://docs.floworks.ai/jesse/n8n\n    quote: In n8n, create a credential of type HTTP Bearer Auth and paste your API key as the token.\nnotes:\n- 'One API key belongs to one account; all searches started with it bill that account and appear in its dashboard. (docs)'\n- 'Browser-based assistants such\
  \ as claude.ai on the web are not supported yet, as they require OAuth sign-in. (docs) No OAuth flow or scopes are documented.'\n- 'Rotation: Claude Code stores the resolved key at registration time; re-register after rotating. Codex reads the env var on every connection.'\n"
source_yaml_url: https://artifacts.apis.io/floworks/authentication/floworks-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- AI Agents
- Sales
- Sales Automation
- Lead Generation
- Email Outreach
- B2B
- MCP
---
