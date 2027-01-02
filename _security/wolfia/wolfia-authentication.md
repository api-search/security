---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Wolfia Authentication
name_suffix: Authentication
oauth_flows: []
overview: Wolfia declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Wolfia
provider_slug: wolfia
scheme_count: 2
schemes:
- authorization_endpoint: https://api.wolfia.com/mcp/authorize
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://api.wolfia.com
  note: The connection signs in as your Wolfia user with OAuth and acts with your role and permissions only (privacy policy). Re-sign-in is required after 90 days without use.
  pkce:
  - S256
  registration_endpoint: https://api.wolfia.com/mcp/register
  scopes:
  - chat:read
  - chat:write
  surface: MCP server (https://api.wolfia.com/mcp)
  token_endpoint: https://api.wolfia.com/mcp/token
  token_endpoint_auth_methods:
  - none
  - client_secret_basic
  - client_secret_post
  type: oauth2
- evidence: https://wolfia.com/llms-full.txt
  note: An Admin creates keys under Settings, Developer, API keys; keys carry scopes (for example questionnaire write access, Trust portal read/write). Header name and key format are documented only in customer-only docs.
  surface: Wolfia API
  type: apiKey
slug: wolfia-authentication
source_filename: wolfia-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Wolfia authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://api.wolfia.com/.well-known/oauth-authorization-server\ndocs: https://wolfia.com/blog/connect-wolfia-to-claude-and-chatgpt\nschemes:\n- type: oauth2\n  surface: MCP server (https://api.wolfia.com/mcp)\n  flow: authorizationCode\n  issuer: https://api.wolfia.com\n  authorization_endpoint: https://api.wolfia.com/mcp/authorize\n  token_endpoint: https://api.wolfia.com/mcp/token\n  registration_endpoint: https://api.wolfia.com/mcp/register\n  grant_types: [authorization_code, refresh_token]\n  pkce: [S256]\n  token_endpoint_auth_methods: [none, client_secret_basic, client_secret_post]\n  scopes: [chat:read, chat:write]\n  note: The connection signs in as your Wolfia user with OAuth and acts with your role and permissions only (privacy policy). Re-sign-in is required after 90 days without use.\n- type: apiKey\n  surface: Wolfia API\n  note: An Admin creates keys under Settings, Developer, API\
  \ keys; keys carry scopes (for example questionnaire write access, Trust portal read/write). Header name and key format are documented only in customer-only docs.\n  evidence: https://wolfia.com/llms-full.txt\nsso:\n  note: The pricing page lists SAML 2.0 single sign-on via Okta and SCIM 2.0 directory sync as workspace settings.\n  evidence: https://wolfia.com/pricing\n"
source_yaml_url: https://artifacts.apis.io/wolfia/authentication/wolfia-authentication.yml
summary_line: 2 schemes
tags:
- Security Questionnaires
- Contract Review
- Trust Center
- GRC
- Artificial Intelligence
- MCP
- Compliance
---
