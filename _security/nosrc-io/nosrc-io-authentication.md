---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: nosrc.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: nosrc.io declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: nosrc.io
provider_slug: nosrc-io
scheme_count: 1
schemes:
- applies_to: https://mcp.nosrc.io/
  authorization_url: https://api.nosrc.io/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  evidence:
  - https://api.nosrc.io/.well-known/oauth-authorization-server
  - https://mcp.nosrc.io/.well-known/oauth-protected-resource
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  name: nosrc OAuth
  pkce:
  - S256
  registration_url: https://api.nosrc.io/oauth/register
  revocation_url: https://api.nosrc.io/oauth/token
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  - private_key_jwt
  token_url: https://api.nosrc.io/oauth/token
  type: oauth2
slug: nosrc-io-authentication
source_filename: nosrc-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://api.nosrc.io/.well-known/oauth-authorization-server\nsummary: 'The MCP server (https://mcp.nosrc.io) is an OAuth 2.0 protected resource (RFC 9728 metadata) whose authorization\n  server is https://api.nosrc.io (RFC 8414 metadata): authorization code + refresh token grants, PKCE S256, dynamic\n  client registration, client ID metadata documents, bearer tokens in the Authorization header. The website dashboard\n  uses email/password sign-in.'\nschemes:\n- name: nosrc OAuth\n  type: oauth2\n  flow: authorizationCode\n  authorization_url: https://api.nosrc.io/authorize\n  token_url: https://api.nosrc.io/oauth/token\n  registration_url: https://api.nosrc.io/oauth/register\n  revocation_url: https://api.nosrc.io/oauth/token\n  pkce:\n  - S256\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  - private_key_jwt\n  bearer_methods:\n\
  \  - header\n  client_id_metadata_document_supported: true\n  applies_to: https://mcp.nosrc.io/\n  evidence:\n  - https://api.nosrc.io/.well-known/oauth-authorization-server\n  - https://mcp.nosrc.io/.well-known/oauth-protected-resource\ndocs: https://nosrc.io/privacy\n"
source_yaml_url: https://artifacts.apis.io/nosrc-io/authentication/nosrc-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- MCP
- AI Agents
- Serverless
- Edge Computing
- Webhook
- Hosting
- Developer Tools
---
