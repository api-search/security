---
anonymous_access: false
api_key_in: []
auth_types:
- oauth2
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: Gossiper Authentication
name_suffix: Authentication
oauth_flows: []
overview: Gossiper secures its APIs with oauth2 and apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Gossiper
provider_slug: gossiper-io
scheme_count: 2
schemes:
- authorizationUrl: https://mcp.gossiper.io/oauth2/authorize
  bearer_methods:
  - header
  grant_types:
  - authorization_code
  name: Gossiper MCP OAuth
  pkce: S256
  registrationUrl: https://mcp.gossiper.io/oauth2/register
  scopes:
  - mcp
  source: https://mcp.gossiper.io/.well-known/oauth-authorization-server
  tokenUrl: https://mcp.gossiper.io/oauth2/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
- description: API key for authentication, alternative to OAuth (as declared in the official MCP registry entry ai.gossiper/shopify-admin-mcp).
  in: header
  name: X-API-Key
  parameter: X-API-Key
  source: https://registry.modelcontextprotocol.io/v0/servers?search=gossiper
  type: apiKey
slug: gossiper-io-authentication
source_filename: gossiper-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://mcp.gossiper.io/.well-known/oauth-protected-resource\n- https://mcp.gossiper.io/.well-known/oauth-authorization-server\n- https://registry.modelcontextprotocol.io/v0/servers?search=gossiper\ndocs: null\nsummary:\n  types: [oauth2, apiKey]\n  note: >-\n    The remote MCP server (https://mcp.gossiper.io/mcp) is protected by OAuth 2.0 per the MCP\n    authorization spec (RFC 9728 protected-resource metadata + RFC 8414 server metadata), with\n    an API key header as an alternative. No REST API authentication is publicly documented.\nschemes:\n- name: Gossiper MCP OAuth\n  type: oauth2\n  grant_types: [authorization_code]\n  authorizationUrl: https://mcp.gossiper.io/oauth2/authorize\n  tokenUrl: https://mcp.gossiper.io/oauth2/token\n  registrationUrl: https://mcp.gossiper.io/oauth2/register\n  pkce: S256\n  token_endpoint_auth_methods: [none]\n  bearer_methods: [header]\n  scopes: [mcp]\n  source: https://mcp.gossiper.io/.well-known/oauth-authorization-server\n\
  - name: X-API-Key\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: API key for authentication, alternative to OAuth (as declared in the official MCP registry entry ai.gossiper/shopify-admin-mcp).\n  source: https://registry.modelcontextprotocol.io/v0/servers?search=gossiper\n"
source_yaml_url: https://artifacts.apis.io/gossiper-io/authentication/gossiper-io-authentication.yml
summary_line: oauth2/apiKey · 2 schemes
tags:
- Company
- MCP
- Shopify
- E-Commerce
- AI Agents
- Artificial Intelligence
- Store Management
---
