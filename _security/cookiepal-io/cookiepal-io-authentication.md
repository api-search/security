---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: CookiePal Authentication
name_suffix: Authentication
oauth_flows: []
overview: CookiePal declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: CookiePal
provider_slug: cookiepal-io
scheme_count: 2
schemes:
- applies_to: https://mcp.cookiepal.io/mcp
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.cookiepal.io/authorize
      refreshUrl: https://mcp.cookiepal.io/token
      scopes:
        email: Email
        https://mcp.cookiepal.io/tools: Use the CookiePal MCP tools
        openid: OpenID
        profile: Profile
      tokenUrl: https://mcp.cookiepal.io/token
  name: CookiePal OAuth
  pkce: S256
  registration_endpoint: https://mcp.cookiepal.io/register
  revocation_endpoint: https://mcp.cookiepal.io/revoke
  token_endpoint_auth_methods:
  - none
  type: oauth2
- applies_to: MCP tools that need no account, e.g. plan_check and forget_install (descriptions say "No account needed"); per the connector guide, planning a page check needs no account.
  name: Anonymous
  type: none
slug: cookiepal-io-authentication
source_filename: cookiepal-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://mcp.cookiepal.io/.well-known/oauth-authorization-server\n- https://mcp.cookiepal.io/.well-known/oauth-protected-resource\n- https://cookiepal.io/help-guide/installation/cookiepal-connector-for-claude\ndocs: https://cookiepal.io/help-guide/installation/cookiepal-connector-for-claude\nschemes:\n- name: CookiePal OAuth\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.cookiepal.io/authorize\n      tokenUrl: https://mcp.cookiepal.io/token\n      refreshUrl: https://mcp.cookiepal.io/token\n      scopes:\n        https://mcp.cookiepal.io/tools: Use the CookiePal MCP tools\n        openid: OpenID\n        email: Email\n        profile: Profile\n  pkce: S256\n  registration_endpoint: https://mcp.cookiepal.io/register\n  revocation_endpoint: https://mcp.cookiepal.io/revoke\n  token_endpoint_auth_methods:\n  - none\n  client_id_metadata_document_supported: true\n  bearer_methods:\n  - header\n\
  \  applies_to: https://mcp.cookiepal.io/mcp\n- name: Anonymous\n  type: none\n  applies_to: MCP tools that need no account, e.g. plan_check and forget_install (descriptions say \"No account needed\"); per the connector guide, planning a page check needs no account.\nsummary: Remote MCP server protected by OAuth 2 authorization code with PKCE (RFC 8414 metadata, RFC 9728 protected-resource metadata, dynamic client registration). Sign-in happens on CookiePal pages; the\n  password never passes through the client.\n"
source_yaml_url: https://artifacts.apis.io/cookiepal-io/authentication/cookiepal-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Consent Management
- Cookies
- Privacy
- GDPR
- MCP
- Compliance
- Google Consent Mode
---
