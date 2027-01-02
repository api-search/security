---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Probo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Probo declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Probo
provider_slug: probo
scheme_count: 4
schemes:
- authorization_endpoint: https://eu.probo.com/api/connect/v1/oauth2/authorize
  description: OAuth 2.0 authorization server per deployment (issuer https://eu.probo.com / https://us.probo.com) with discovery, PKCE (S256), dynamic client registration and refresh tokens. Used by interactive MCP clients and the prb CLI.
  flows:
    authorization_code:
      pkce:
      - S256
    device_code:
      grant: urn:ietf:params:oauth:grant-type:device_code
      used_by: prb auth login
    refresh_token: {}
  issuer: https://eu.probo.com
  name: oauth2
  registration_endpoint: https://eu.probo.com/api/connect/v1/oauth2/register
  scopes: scopes/probo-scopes.yml
  token_endpoint: https://eu.probo.com/api/connect/v1/oauth2/token
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
- description: 'Scoped access token created from the account menu under OAuth tokens and sent as Authorization: Bearer <oauth-token> on GraphQL and MCP requests. Store it in a secret manager and rotate it after suspected disclosure.'
  name: oauth-token-bearer
  scheme: bearer
  type: http
- description: Device Agent API enrollment token issued when a device is created; used only by device agents.
  docs: https://www.probo.com/docs/developers/api/agent/authentication
  name: device-enrollment-token
  scheme: bearer
  type: http
- description: Outbound webhook deliveries are HMAC-SHA256 signed with a whsec_ signing secret; verify against the raw body.
  docs: https://www.probo.com/docs/developers/api/webhooks/signature-verification
  name: webhook-signature
  type: hmac
slug: probo-authentication
source_filename: probo-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://www.probo.com/docs/developers/api-overview\n- https://www.probo.com/docs/developers/api/mcp/authentication\n- https://www.probo.com/docs/developers/cli/authentication\n- https://eu.probo.com/.well-known/oauth-authorization-server\ndocs: https://www.probo.com/docs/developers/api/mcp/authentication\nschemes:\n- name: oauth2\n  type: oauth2\n  description: OAuth 2.0 authorization server per deployment (issuer https://eu.probo.com / https://us.probo.com) with discovery,\n    PKCE (S256), dynamic client registration and refresh tokens. Used by interactive MCP clients and the prb CLI.\n  flows:\n    authorization_code:\n      pkce:\n      - S256\n    device_code:\n      grant: urn:ietf:params:oauth:grant-type:device_code\n      used_by: prb auth login\n    refresh_token: {}\n  issuer: https://eu.probo.com\n  authorization_endpoint: https://eu.probo.com/api/connect/v1/oauth2/authorize\n  token_endpoint: https://eu.probo.com/api/connect/v1/oauth2/token\n\
  \  registration_endpoint: https://eu.probo.com/api/connect/v1/oauth2/register\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  scopes: scopes/probo-scopes.yml\n- name: oauth-token-bearer\n  type: http\n  scheme: bearer\n  description: 'Scoped access token created from the account menu under OAuth tokens and sent as Authorization: Bearer <oauth-token>\n    on GraphQL and MCP requests. Store it in a secret manager and rotate it after suspected disclosure.'\n- name: device-enrollment-token\n  type: http\n  scheme: bearer\n  description: Device Agent API enrollment token issued when a device is created; used only by device agents.\n  docs: https://www.probo.com/docs/developers/api/agent/authentication\n- name: webhook-signature\n  type: hmac\n  description: Outbound webhook deliveries are HMAC-SHA256 signed with a whsec_ signing secret; verify against the raw body.\n  docs: https://www.probo.com/docs/developers/api/webhooks/signature-verification\n\
  not_substitutes: SSO sessions and SCIM tokens should not be substituted for an OAuth access token.\n"
source_yaml_url: https://artifacts.apis.io/probo/authentication/probo-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Compliance
- Security
- GRC
- SOC 2
- ISO 27001
- GDPR
- Open Source
- GraphQL
- MCP
- Trust Center
- Risk Management
---
