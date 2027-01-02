---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: RankAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: RankAI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: RankAI
provider_slug: rankai
scheme_count: 2
schemes:
- applies_to: RankAI Articles API (https://rankai.ai/api/v1)
  evidence: There is no API key, webhook, RSS feed or code package. Your developer uses two read-only addresses that return the articles as data
  name: none
  source: https://docs.rankai.ai/settings/integrations/custom-site.md
  type: none
- applies_to: RankAI MCP Server (https://rankai.ai/api/mcp)
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flows:
    authorizationCode:
      authorizationUrl: https://rankai.ai/api/oauth/authorize
      refreshUrl: https://rankai.ai/api/oauth/token
      scopes:
      - mcp:read
      - mcp:write
      - mcp:agent
      tokenUrl: https://rankai.ai/api/oauth/token
  name: rankaiOAuth
  pkce:
  - S256
  registration_endpoint: https://rankai.ai/api/oauth/register
  revocation_endpoint: https://rankai.ai/api/oauth/revoke
  source: https://rankai.ai/.well-known/oauth-authorization-server
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
slug: rankai-authentication
source_filename: rankai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.rankai.ai/settings/integrations/custom-site.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.rankai.ai/settings/integrations/custom-site.md\ndocs: https://docs.rankai.ai/settings/integrations/custom-site.md\nsources:\n- https://docs.rankai.ai/settings/integrations/custom-site.md\n- https://rankai.ai/.well-known/oauth-authorization-server\n- https://rankai.ai/.well-known/oauth-protected-resource\nsummary: The Articles API is public and unauthenticated (\"All of them are public, read-only and need no key.\"); the remote MCP server at https://rankai.ai/api/mcp is protected by OAuth 2.0 authorization code with PKCE, issued by https://rankai.ai.\nschemes:\n- name: none\n  type: none\n  applies_to: RankAI Articles API (https://rankai.ai/api/v1)\n  evidence: There is no API key, webhook, RSS feed or code package. Your developer uses two read-only addresses that return the articles as data\n  source: https://docs.rankai.ai/settings/integrations/custom-site.md\n- name: rankaiOAuth\n  type: oauth2\n  applies_to:\
  \ RankAI MCP Server (https://rankai.ai/api/mcp)\n  bearer_methods: [header]\n  flows:\n    authorizationCode:\n      authorizationUrl: https://rankai.ai/api/oauth/authorize\n      tokenUrl: https://rankai.ai/api/oauth/token\n      refreshUrl: https://rankai.ai/api/oauth/token\n      scopes: [mcp:read, mcp:write, mcp:agent]\n  pkce: [S256]\n  registration_endpoint: https://rankai.ai/api/oauth/register\n  revocation_endpoint: https://rankai.ai/api/oauth/revoke\n  token_endpoint_auth_methods: [none, client_secret_post, client_secret_basic]\n  client_id_metadata_document_supported: true\n  source: https://rankai.ai/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/rankai/authentication/rankai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- SEO
- Generative Engine Optimization
- AI Search
- Content Automation
- Marketing
- Content Management
---
