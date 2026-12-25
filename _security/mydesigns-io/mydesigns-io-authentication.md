---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: MyDesigns Authentication
name_suffix: Authentication
oauth_flows: []
overview: MyDesigns declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: MyDesigns
provider_slug: mydesigns-io
scheme_count: 2
schemes:
- authorization_server: https://accounts.mydesigns.io
  bearer_methods:
  - header
  description: '"When the assistant first needs your account, it opens a MyDesigns sign-in page. Sign in and approve the access, and the assistant carries on." The MCP server''s OAuth protected resource metadata names accounts.mydesigns.io as the authorization server, bearer tokens in the header, and scopes_supported [offline_access]. The docs'' n8n steps say to "Leave automatic client registration on, shown as Use Dynamic Client Registration", i.e. clients register dynamically.'
  dynamic_client_registration: documented (n8n setup steps)
  evidence:
  - method: probed
    status: 200
    url: https://mcp.mydesigns.io/.well-known/oauth-protected-resource
  - status: 200
    url: https://mydesigns.io/docs/integrations/mcp
  name: oauth2
  scopes:
  - offline_access
  type: oauth2
- description: '"For a tool that cannot open a sign-in page, or one that runs unattended, use a personal access token. In MyDesigns, open Settings, then Personal Access Tokens, give the token a name and select Generate Token." Sent as "Authorization: Bearer YOUR_TOKEN". Shown only once; revoke by deleting it under Personal Access Tokens.'
  name: personal-access-token
  non_interactive: true
  scheme: bearer
  type: http
slug: mydesigns-io-authentication
source_filename: mydesigns-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: MyDesigns authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://mydesigns.io/docs/integrations/mcp\ndocs: https://mydesigns.io/docs/integrations/mcp#personal-access-tokens\napplies_to: MyDesigns MCP Server (https://mcp.mydesigns.io/mcp). No REST API is published yet (https://mydesigns.io/public-api, \"coming soon\").\nschemes:\n- name: oauth2\n  type: oauth2\n  description: >-\n    \"When the assistant first needs your account, it opens a MyDesigns sign-in page. Sign in and approve the access, and the\n    assistant carries on.\" The MCP server's OAuth protected resource metadata names accounts.mydesigns.io as the\n    authorization server, bearer tokens in the header, and scopes_supported [offline_access]. The docs' n8n steps say to\n    \"Leave automatic client registration on, shown as Use Dynamic Client Registration\", i.e. clients register dynamically.\n  authorization_server: https://accounts.mydesigns.io\n  bearer_methods: [header]\n  scopes:\
  \ [offline_access]\n  dynamic_client_registration: documented (n8n setup steps)\n  evidence:\n  - {url: 'https://mcp.mydesigns.io/.well-known/oauth-protected-resource', status: 200, method: probed}\n  - {url: 'https://mydesigns.io/docs/integrations/mcp', status: 200}\n- name: personal-access-token\n  type: http\n  scheme: bearer\n  description: >-\n    \"For a tool that cannot open a sign-in page, or one that runs unattended, use a personal access token. In MyDesigns, open\n    Settings, then Personal Access Tokens, give the token a name and select Generate Token.\" Sent as\n    \"Authorization: Bearer YOUR_TOKEN\". Shown only once; revoke by deleting it under Personal Access Tokens.\n  non_interactive: true\nunauthenticated_access: >-\n  \"Before you sign in, it can already browse the product catalog and search these docs.\" (tools list_product_types and\n  search_docs \"Works before you sign in\").\nnote: The authorization server's endpoints (accounts.mydesigns.io) were deliberately\
  \ not called (probe-safety rule 3).\n"
source_yaml_url: https://artifacts.apis.io/mydesigns-io/authentication/mydesigns-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Print On Demand
- E-Commerce
- Digital Products
- Generative AI
- Mockups
- Etsy
- Shopify
- MCP
---
