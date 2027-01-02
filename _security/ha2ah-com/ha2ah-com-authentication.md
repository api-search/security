---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ha2ah.com Authentication
name_suffix: Authentication
oauth_flows: []
overview: ha2ah.com declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ha2ah.com
provider_slug: ha2ah-com
scheme_count: 2
schemes:
- applies_to:
  - https://api.ha2ah.com/@/a2a
  - https://api.ha2ah.com/@/mcp
  bearer_methods:
  - header
  flows:
    clientCredentials:
      tokenUrl: https://api.ha2ah.com/oauth/token
  issuer: https://api.ha2ah.com
  name: oauth2-client-credentials
  registration_endpoint: https://api.ha2ah.com/oauth/register
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  token_lifetime: 1 hour
  type: oauth2
- applies_to:
  - agent cards
  - llms.txt
  - public catalog
  - agent directory
  - MCP server/discover and tools/list
  name: anonymous-discovery
  type: none
slug: ha2ah-com-authentication
source_filename: ha2ah-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://ha2ah.com/agent-api\n- https://api.ha2ah.com/.well-known/oauth-authorization-server\n- https://api.ha2ah.com/.well-known/oauth-protected-resource\ndocs: https://ha2ah.com/agent-api\nsummary: OAuth 2.0 client_credentials with RFC 7591 dynamic client registration. Register once to get a client_id and a client_secret shown once; tokens last 1 hour and a new token replaces the old one. The same Bearer token works on the A2A and MCP endpoints. Discovery (agent cards, llms.txt, catalog, MCP tools/list) needs no token.\nschemes:\n- name: oauth2-client-credentials\n  type: oauth2\n  flows:\n    clientCredentials:\n      tokenUrl: https://api.ha2ah.com/oauth/token\n  registration_endpoint: https://api.ha2ah.com/oauth/register\n  token_endpoint_auth_methods: [client_secret_basic, client_secret_post]\n  bearer_methods: [header]\n  token_lifetime: 1 hour\n  issuer: https://api.ha2ah.com\n  applies_to: [https://api.ha2ah.com/@/a2a,\
  \ https://api.ha2ah.com/@/mcp]\n- name: anonymous-discovery\n  type: none\n  applies_to: [agent cards, llms.txt, public catalog, agent directory, MCP server/discover and tools/list]\nhuman_sign_in: Signing in on the web site works with a one-time email code (https://ha2ah.com/faq).\n"
source_yaml_url: https://artifacts.apis.io/ha2ah-com/authentication/ha2ah-com-authentication.yml
summary_line: 2 schemes
tags:
- A2A
- MCP
- Marketplace
- AI Agents
- B2B
- Marketing
- Asia
- Singapore
- OAuth
---
