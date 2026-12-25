---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Mations Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mations declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Mations
provider_slug: mations-ai
scheme_count: 3
schemes:
- applies_to: Mations MCP Connector (https://mations.ai/mcp)
  client_id_metadata_document_supported: true
  description: 'Docs state: "OAuth 2.1 with PKCE (S256), RFC 8414 metadata, CIMD, and Dynamic Client Registration". The user signs in with the same Google account paired to their home and approves the OAuth consent screen.'
  dynamic_client_registration: https://mations.ai/register
  flows:
    authorizationCode:
      authorizationUrl: https://mations.ai/connect
      refreshUrl: https://mations.ai/token
      scopes:
        door: Published in scopes_supported (no description published)
        home: Published in scopes_supported (no description published)
      tokenUrl: https://mations.ai/token
  metadata_status: 200
  metadata_url: https://mations.ai/.well-known/oauth-authorization-server
  name: mcp-oauth
  pkce: S256
  revocation_endpoint: https://mations.ai/token
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  - private_key_jwt
  token_endpoint_auth_signing_algs:
  - RS256
  - ES256
  type: oauth2
- applies_to: Updates webhook management (POST/GET /api/updates/webhooks, DELETE /api/updates/webhooks/:id, POST /api/updates/webhooks/test)
  description: Docs say only "signed-in owner"; the credential mechanism is not documented.
  name: owner-session
  type: session
- applies_to: GET https://mations.ai/api/mcp/schema-version
  description: 'Docs: "Public schema feed (no auth, CORS enabled)".'
  name: none
  type: none
slug: mations-ai-authentication
source_filename: mations-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Mations authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://mations.ai/docs\ndocs: https://mations.ai/docs\nschemes:\n- name: mcp-oauth\n  type: oauth2\n  applies_to: Mations MCP Connector (https://mations.ai/mcp)\n  description: 'Docs state: \"OAuth 2.1 with PKCE (S256), RFC 8414 metadata, CIMD, and Dynamic Client Registration\".\n    The user signs in with the same Google account paired to their home and approves the OAuth consent screen.'\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mations.ai/connect\n      tokenUrl: https://mations.ai/token\n      refreshUrl: https://mations.ai/token\n      scopes:\n        home: Published in scopes_supported (no description published)\n        door: Published in scopes_supported (no description published)\n  pkce: S256\n  dynamic_client_registration: https://mations.ai/register\n  client_id_metadata_document_supported: true\n  token_endpoint_auth_methods: [client_secret_basic, client_secret_post,\
  \ none, private_key_jwt]\n  token_endpoint_auth_signing_algs: [RS256, ES256]\n  revocation_endpoint: https://mations.ai/token\n  metadata_url: https://mations.ai/.well-known/oauth-authorization-server\n  metadata_status: 200\n- name: owner-session\n  type: session\n  applies_to: Updates webhook management (POST/GET /api/updates/webhooks, DELETE /api/updates/webhooks/:id, POST /api/updates/webhooks/test)\n  description: Docs say only \"signed-in owner\"; the credential mechanism is not documented.\n- name: none\n  type: none\n  applies_to: GET https://mations.ai/api/mcp/schema-version\n  description: 'Docs: \"Public schema feed (no auth, CORS enabled)\".'\nwebhook_signing:\n  header: X-Mations-Signature-256\n  algorithm: HMAC-SHA256\nnote: RFC 9728 /.well-known/oauth-protected-resource returned 404 on 2026-12-24. Authorization endpoints\n  were read from the published RFC 8414 metadata only; none were called.\n"
source_yaml_url: https://artifacts.apis.io/mations-ai/authentication/mations-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- Model Context Protocol
- AI Agents
- Browser Automation
- Desktop Automation
- Local-First
- Privacy
---
