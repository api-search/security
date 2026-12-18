---
anonymous_access: false
api_key_in: []
auth_types: []
description: The only programmatic surface Draftbit documents is its remote MCP server (https://mcp.draftbit.com/mcp). It authenticates with OAuth 2.0 through a browser sign-in; the docs state "There is no API key to create or paste." The authorization server is Clerk-hosted at clerk.draftbit.com, discovered from the server's RFC 9728 protected-resource metadata (fetched 2026-12-15, HTTP 200).
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Draftbit Authentication
name_suffix: Authentication
oauth_flows: []
overview: Draftbit declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Draftbit
provider_slug: draftbit
scheme_count: 1
schemes:
- authorization_server_metadata: https://mcp.draftbit.com/.well-known/oauth-authorization-server
  authorization_url: https://clerk.draftbit.com/oauth/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  device_authorization_url: https://clerk.draftbit.com/oauth/device_authorization
  flows:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  in: header
  issuer: https://clerk.draftbit.com
  name: draftbitOAuth
  note: Values read from the two published discovery documents (GET only). Token, authorize and device endpoints were not called.
  pkce:
  - S256
  protected_resource_metadata: https://mcp.draftbit.com/.well-known/oauth-protected-resource/mcp
  resource: https://mcp.draftbit.com/mcp
  revocation_url: https://clerk.draftbit.com/oauth/token/revoke
  scopes:
  - profile
  - email
  - draftbit:build
  - draftbit:publish
  token_endpoint_auth_methods:
  - client_secret_basic
  - none
  - client_secret_post
  token_url: https://clerk.draftbit.com/oauth/token
  type: oauth2
  verified: probed
slug: draftbit-authentication
source_filename: draftbit-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://docs.draftbit.com/features/mcp-server\ndocs: https://docs.draftbit.com/features/mcp-server\nname: Draftbit authentication\ndescription: The only programmatic surface Draftbit documents is its remote MCP server (https://mcp.draftbit.com/mcp). It authenticates with OAuth 2.0 through a browser sign-in; the docs state \"There is no API key to create or paste.\" The authorization server is Clerk-hosted at clerk.draftbit.com, discovered from the server's RFC 9728 protected-resource metadata (fetched 2026-12-15, HTTP 200).\nschemes:\n- name: draftbitOAuth\n  type: oauth2\n  in: header\n  bearer_methods: [header]\n  resource: https://mcp.draftbit.com/mcp\n  protected_resource_metadata: https://mcp.draftbit.com/.well-known/oauth-protected-resource/mcp\n  authorization_server_metadata: https://mcp.draftbit.com/.well-known/oauth-authorization-server\n  issuer: https://clerk.draftbit.com\n  authorization_url: https://clerk.draftbit.com/oauth/authorize\n\
  \  token_url: https://clerk.draftbit.com/oauth/token\n  revocation_url: https://clerk.draftbit.com/oauth/token/revoke\n  device_authorization_url: https://clerk.draftbit.com/oauth/device_authorization\n  flows: [authorization_code, refresh_token, 'urn:ietf:params:oauth:grant-type:device_code']\n  pkce: [S256]\n  token_endpoint_auth_methods: [client_secret_basic, none, client_secret_post]\n  client_id_metadata_document_supported: true\n  scopes: [profile, email, 'draftbit:build', 'draftbit:publish']\n  verified: probed\n  note: Values read from the two published discovery documents (GET only). Token, authorize and device endpoints were not called.\napi_keys: none documented for the Draftbit platform itself. (Users can supply their own OpenAI/Anthropic/OpenRouter keys for the AI agent; those are third-party credentials, not Draftbit API auth.)\nauthorization_model: 'Consent screen offers permission levels Read, Build and Publish, each including the previous; the agent also inherits the user''s\
  \ workspace role (Viewer/Editor...) and plan limits. Source: https://docs.draftbit.com/features/mcp-server#permission-levels'\n"
source_yaml_url: https://artifacts.apis.io/draftbit/authentication/draftbit-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI App Builder
- Low Code
- Mobile Apps
- Web Apps
- Visual Development
- MCP
- Developer Tools
---
