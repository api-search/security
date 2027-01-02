---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: NOCRUMBS Authentication
name_suffix: Authentication
oauth_flows: []
overview: NOCRUMBS declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: NOCRUMBS
provider_slug: nocrumbs-io
scheme_count: 2
schemes:
- flows:
    authorizationCode:
      authorizationUrl: https://mcp.nocrumbs.io/oauth/authorize
      pkce: S256
      registrationUrl: https://mcp.nocrumbs.io/oauth/register
      revocationUrl: https://mcp.nocrumbs.io/oauth/revoke
      scopes:
      - read
      - write
      tokenUrl: https://mcp.nocrumbs.io/oauth/token
  metadata: https://mcp.nocrumbs.io/.well-known/oauth-authorization-server
  name: oauth2
  note: Only owners and admins of an organization can connect a tool; a connection counts as one of the organization's API keys and a tool unused for 30 days must sign in again.
  protected_resource_metadata: https://mcp.nocrumbs.io/.well-known/oauth-protected-resource/mcp
  type: oauth2
- format: Bearer ncr_your_key
  header: Authorization
  key_prefix: ncr_
  name: apiKey
  note: Created by owners and admins under Settings > API keys; access "Read only" (default) or "Read and change"; scoped to all of the organization's sites or chosen sites; shown only once. No key can change site settings, members, or billing.
  scheme: bearer
  type: http
slug: nocrumbs-io-authentication
source_filename: nocrumbs-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://nocrumbs.io/docs/mcp.md\ndocs: https://nocrumbs.io/docs/mcp/\nsummary: The only documented programmatic surface is the remote MCP server at https://mcp.nocrumbs.io/mcp. Clients either sign in (OAuth 2.0 authorization code with PKCE, discovered through RFC 9728 protected-resource metadata) or send an organization API key as a Bearer token. The site tracking script needs no key.\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.nocrumbs.io/oauth/authorize\n      tokenUrl: https://mcp.nocrumbs.io/oauth/token\n      registrationUrl: https://mcp.nocrumbs.io/oauth/register\n      revocationUrl: https://mcp.nocrumbs.io/oauth/revoke\n      pkce: S256\n      scopes: [read, write]\n  metadata: https://mcp.nocrumbs.io/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://mcp.nocrumbs.io/.well-known/oauth-protected-resource/mcp\n  note: Only\
  \ owners and admins of an organization can connect a tool; a connection counts as one of the organization's API keys and a tool unused for 30 days must sign in again.\n- name: apiKey\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: \"Bearer ncr_your_key\"\n  key_prefix: ncr_\n  note: Created by owners and admins under Settings > API keys; access \"Read only\" (default) or \"Read and change\"; scoped to all of the organization's sites or chosen sites; shown only once. No key can change site settings, members, or billing.\n"
source_yaml_url: https://artifacts.apis.io/nocrumbs-io/authentication/nocrumbs-io-authentication.yml
summary_line: 2 schemes
tags:
- Analytics
- Web Analytics
- Privacy
- Cookieless
- MCP
- AI Tools
- Company
---
