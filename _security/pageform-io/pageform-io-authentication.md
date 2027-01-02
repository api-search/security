---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Pageform Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pageform declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Pageform
provider_slug: pageform-io
scheme_count: 1
schemes:
- bearer_methods:
  - header
  description: Sign-in and approval happen on Pageform; requests run as the user with the same workspace role and plan checks as the app. The resource server advertises a Supabase Auth authorization server via RFC 9728 protected-resource metadata.
  dynamic_client_registration: https://qjfmkmyxbrxzgzuguhih.supabase.co/auth/v1/oauth/clients/register
  flows:
    authorizationCode:
      authorizationUrl: https://qjfmkmyxbrxzgzuguhih.supabase.co/auth/v1/oauth/authorize
      refreshUrl: https://qjfmkmyxbrxzgzuguhih.supabase.co/auth/v1/oauth/token
      tokenUrl: https://qjfmkmyxbrxzgzuguhih.supabase.co/auth/v1/oauth/token
  name: PageformOAuth
  openid_connect: true
  pkce:
  - S256
  - plain
  surface: MCP server https://mcp.pageform.io/mcp
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
slug: pageform-io-authentication
source_filename: pageform-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://mcp.pageform.io/.well-known/oauth-protected-resource\n- https://qjfmkmyxbrxzgzuguhih.supabase.co/.well-known/oauth-authorization-server/auth/v1\n- https://pageform.io/docs/integrations/claude\ndocs: https://pageform.io/docs/integrations/claude\nschemes:\n- name: PageformOAuth\n  type: oauth2\n  surface: MCP server https://mcp.pageform.io/mcp\n  description: Sign-in and approval happen on Pageform; requests run as the user with the same workspace role and plan checks as the app. The resource server advertises a Supabase Auth authorization server via RFC 9728 protected-resource metadata.\n  bearer_methods: [header]\n  flows:\n    authorizationCode:\n      authorizationUrl: https://qjfmkmyxbrxzgzuguhih.supabase.co/auth/v1/oauth/authorize\n      tokenUrl: https://qjfmkmyxbrxzgzuguhih.supabase.co/auth/v1/oauth/token\n      refreshUrl: https://qjfmkmyxbrxzgzuguhih.supabase.co/auth/v1/oauth/token\n  pkce: [S256, plain]\n\
  \  dynamic_client_registration: https://qjfmkmyxbrxzgzuguhih.supabase.co/auth/v1/oauth/clients/register\n  token_endpoint_auth_methods: [client_secret_basic, client_secret_post, none]\n  openid_connect: true\nsummary:\n  public_rest_api: false\n  note: Pageform publishes no public REST API; the only programmatic surface is the OAuth-protected remote MCP connector.\n"
source_yaml_url: https://artifacts.apis.io/pageform-io/authentication/pageform-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Data Rooms
- Document Sharing
- Due Diligence
- Fundraising
- MCP
- AI Agents
- E-Signature
---
