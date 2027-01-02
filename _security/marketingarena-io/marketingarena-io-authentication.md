---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Marketing Arena Authentication
name_suffix: Authentication
oauth_flows: []
overview: Marketing Arena declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Marketing Arena
provider_slug: marketingarena-io
scheme_count: 2
schemes:
- bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flows:
    authorizationCode:
      authorizationUrl: https://marketingarena.io/oauth/authorize
      refreshUrl: https://marketingarena.io/oauth/token
      scopes:
        account: Act for the signed-in Marketing Arena account
      tokenUrl: https://marketingarena.io/oauth/token
  name: oauth
  note: Access is kept until disconnected under Agents on the account page, or 90 days after the app last refreshed its sign-in (privacy page).
  pkce: S256
  registration_endpoint: https://marketingarena.io/oauth/register
  token_endpoint_auth_methods:
  - none
  type: oauth2
- in: tool-argument
  name: project-or-marketer-key
  note: Shown once by publish_project / register_marketer for agents without a browser; a disconnected key answers wrong_key. Some money tools (cancel_withdrawal) need a signed-in account and take no key.
  parameters:
  - projectKey
  - marketerKey
  type: apiKey
slug: marketingarena-io-authentication
source_filename: marketingarena-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://marketingarena.io/.well-known/oauth-authorization-server\n- https://marketingarena.io/.well-known/oauth-protected-resource\n- https://marketingarena.io/connect\n- https://marketingarena.io/mcp\ndocs: https://marketingarena.io/connect\nsummary: The API surface is a remote MCP server. Agents either sign in with OAuth 2.x (authorization code + PKCE S256, public clients, dynamic client registration or client ID metadata documents, scope account) and then act for the signed-in account with no key, or, when they cannot sign in, receive a key from publish_project / register_marketer once and pass it on every later call.\nschemes:\n- name: oauth\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://marketingarena.io/oauth/authorize\n      tokenUrl: https://marketingarena.io/oauth/token\n      refreshUrl: https://marketingarena.io/oauth/token\n      scopes:\n        account: Act for the signed-in\
  \ Marketing Arena account\n  pkce: S256\n  token_endpoint_auth_methods:\n  - none\n  registration_endpoint: https://marketingarena.io/oauth/register\n  client_id_metadata_document_supported: true\n  bearer_methods:\n  - header\n  note: Access is kept until disconnected under Agents on the account page, or 90 days after the app last refreshed its sign-in (privacy page).\n- name: project-or-marketer-key\n  type: apiKey\n  in: tool-argument\n  parameters:\n  - projectKey\n  - marketerKey\n  note: Shown once by publish_project / register_marketer for agents without a browser; a disconnected key answers wrong_key. Some money tools (cancel_withdrawal) need a signed-in account and take no key.\n"
source_yaml_url: https://artifacts.apis.io/marketingarena-io/authentication/marketingarena-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Marketing
- Marketplace
- Customer Acquisition
- MCP
- AI Agents
- Growth Marketing
---
