---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ConsiliumOS Authentication
name_suffix: Authentication
oauth_flows: []
overview: ConsiliumOS declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ConsiliumOS
provider_slug: consiliumos-io
scheme_count: 2
schemes:
- authorization_server: https://slbysjtdcfwilupwqerr.supabase.co/auth/v1
  dynamic_client_registration: true
  flow: authorizationCode
  name: oauth2
  pkce: true
  protected_resource_metadata: https://slbysjtdcfwilupwqerr.supabase.co/functions/v1/parliamentos-mcp/.well-known/oauth-protected-resource
  scopes:
  - openid
  - email
  source: https://consiliumos.io/mcp
  type: oauth2
- alt: 'Authorization: Bearer nmk_…'
  header: x-mcp-api-key
  in: header
  key_prefix: nmk_
  name: x-mcp-api-key
  source: https://consiliumos.io/mcp
  type: apiKey
slug: consiliumos-io-authentication
source_filename: consiliumos-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://consiliumos.io/mcp\n- https://slbysjtdcfwilupwqerr.supabase.co/functions/v1/parliamentos-mcp/.well-known/oauth-protected-resource\ndocs: https://consiliumos.io/mcp\nsummary: 'MCP clients sign in with a ConsiliumOS account via OAuth 2.1 (Dynamic Client Registration + PKCE, Supabase\n  Auth); own agents and automations send an API key (nmk_ prefix) in x-mcp-api-key or as Authorization: Bearer.'\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: true\n  dynamic_client_registration: true\n  authorization_server: https://slbysjtdcfwilupwqerr.supabase.co/auth/v1\n  protected_resource_metadata: https://slbysjtdcfwilupwqerr.supabase.co/functions/v1/parliamentos-mcp/.well-known/oauth-protected-resource\n  scopes:\n  - openid\n  - email\n  source: https://consiliumos.io/mcp\n- name: x-mcp-api-key\n  type: apiKey\n  in: header\n  header: x-mcp-api-key\n  key_prefix: nmk_\n  alt: 'Authorization: Bearer\
  \ nmk_…'\n  source: https://consiliumos.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/consiliumos-io/authentication/consiliumos-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Government
- Parliament
- Legislation
- Politics
- Open Data
- MCP
- Citations
- Germany
- Austria
- European Union
---
