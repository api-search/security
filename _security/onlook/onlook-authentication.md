---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: Onlook Authentication
name_suffix: Authentication
oauth_flows: []
overview: Onlook declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Onlook
provider_slug: onlook
scheme_count: 2
schemes:
- applies_to:
  - https://mcp.onlook.com/mcp
  - http://127.0.0.1:47820/mcp
  authorization_server_metadata: https://auth.onlook.com/.well-known/oauth-authorization-server
  bearer_methods_supported:
  - header
  code_challenge_methods_supported:
  - S256
  docs_quote: Onlook has no API key to give. Signing in means the person chooses **Allow** in Onlook.
  grant_types_supported:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  - urn:ietf:params:oauth:grant-type:token-exchange
  issuer: https://auth.onlook.com
  name: Onlook OAuth
  openid_configuration: https://auth.onlook.com/.well-known/openid-configuration
  scopes:
  - openid
  - profile
  - email
  - offline_access
  type: oauth2
- name: OpenID Connect
  openIdConnectUrl: https://auth.onlook.com/.well-known/openid-configuration
  type: openIdConnect
slug: onlook-authentication
source_filename: onlook-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource:\n- https://mcp.onlook.com/.well-known/oauth-protected-resource/mcp\n- https://auth.onlook.com/.well-known/oauth-authorization-server\n- https://auth.onlook.com/.well-known/openid-configuration\n- https://docs.onlook.com/agents/setup.md\ndocs: https://docs.onlook.com/agents/setup.md\nsummary: >-\n  Onlook MCP (local and the experimental hosted endpoint) signs in with OAuth against\n  auth.onlook.com; there is no API key. On the local server, signing in means the person chooses\n  Allow in the Onlook app. The docs also describe a connection-file tokenUrl for apps that connect\n  by URL but cannot sign in, to be treated like a password.\nschemes:\n- name: Onlook OAuth\n  type: oauth2\n  issuer: https://auth.onlook.com\n  authorization_server_metadata: https://auth.onlook.com/.well-known/oauth-authorization-server\n  openid_configuration: https://auth.onlook.com/.well-known/openid-configuration\n  grant_types_supported: [authorization_code,\
  \ refresh_token, 'urn:ietf:params:oauth:grant-type:device_code', 'urn:ietf:params:oauth:grant-type:token-exchange']\n  code_challenge_methods_supported: [S256]\n  scopes: [openid, profile, email, offline_access]\n  bearer_methods_supported: [header]\n  applies_to: [https://mcp.onlook.com/mcp, http://127.0.0.1:47820/mcp]\n  docs_quote: \"Onlook has no API key to give. Signing in means the person chooses **Allow** in Onlook.\"\n- name: OpenID Connect\n  type: openIdConnect\n  openIdConnectUrl: https://auth.onlook.com/.well-known/openid-configuration\n"
source_yaml_url: https://artifacts.apis.io/onlook/authentication/onlook-authentication.yml
summary_line: 2 schemes
tags:
- Developer Tools
- Design Tools
- Web Prototyping
- MCP
- Open Source
- AI Agents
- Visual Editor
---
