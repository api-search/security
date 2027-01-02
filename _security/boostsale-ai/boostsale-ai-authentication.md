---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Boost Sales AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Boost Sales AI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Boost Sales AI
provider_slug: boostsale-ai
scheme_count: 2
schemes:
- applies_to: https://mcp.boostsale.ai/free
  evidence: 'Don''t have an account? Add this address instead: https://mcp.boostsale.ai/free. It asks for no sign-in'
  name: none
  type: none
- applies_to: https://mcp.boostsale.ai/mcp
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.boostsale.ai/authorize
      refreshUrl: https://mcp.boostsale.ai/token
      scopes:
        read: read-only access
        write: let it make changes
      tokenUrl: https://mcp.boostsale.ai/token
  name: oauth2
  pkce:
  - S256
  probe: initialize without a token returned 401 invalid_token with WWW-Authenticate resource_metadata
  registration_endpoint: https://mcp.boostsale.ai/register
  revocation_endpoint: https://mcp.boostsale.ai/revoke
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
slug: boostsale-ai-authentication
source_filename: boostsale-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://boostsale.ai/mcp\n- https://mcp.boostsale.ai/.well-known/oauth-protected-resource/mcp\n- https://mcp.boostsale.ai/.well-known/oauth-authorization-server\ndocs: https://boostsale.ai/mcp\nsummary: Boost Sales AI publishes no REST API. Its agent surface is two remote MCP servers. https://mcp.boostsale.ai/free takes no authentication; https://mcp.boostsale.ai/mcp is an OAuth 2.0 protected resource (RFC 9728 metadata) whose authorization server supports authorization code with PKCE S256, refresh tokens and dynamic client registration. Users sign in, pick a workspace and choose whether the assistant may make changes or only look.\nschemes:\n- name: none\n  type: none\n  applies_to: https://mcp.boostsale.ai/free\n  evidence: 'Don''t have an account? Add this address instead: https://mcp.boostsale.ai/free. It asks for no sign-in'\n- name: oauth2\n  type: oauth2\n  applies_to: https://mcp.boostsale.ai/mcp\n  bearer_methods:\
  \ [header]\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.boostsale.ai/authorize\n      tokenUrl: https://mcp.boostsale.ai/token\n      refreshUrl: https://mcp.boostsale.ai/token\n      scopes: {read: read-only access, write: let it make changes}\n  registration_endpoint: https://mcp.boostsale.ai/register\n  revocation_endpoint: https://mcp.boostsale.ai/revoke\n  pkce: [S256]\n  token_endpoint_auth_methods: [none, client_secret_post, client_secret_basic]\n  client_id_metadata_document_supported: true\n  probe: initialize without a token returned 401 invalid_token with WWW-Authenticate resource_metadata\n"
source_yaml_url: https://artifacts.apis.io/boostsale-ai/authentication/boostsale-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Sales
- Cold Email
- AI SDR
- Email Deliverability
- Lead Generation
- MCP
- B2B
---
