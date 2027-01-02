---
anonymous_access: false
api_key_in: []
auth_types: []
description: The Scape MCP server (https://api.v2.scape.app/mcp) authenticates with OAuth (browser sign-in to a Scape account, authorization server https://authkit.scape.app, PKCE S256, dynamic client registration) or with a Scape-issued API key sent as a Bearer token. A Scape account with a connected inbox is required; signing in through MCP does not create an account.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Scape Authentication
name_suffix: Authentication
oauth_flows: []
overview: Scape declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Scape
provider_slug: scape-app
scheme_count: 2
schemes:
- authorization_server_metadata: https://authkit.scape.app/.well-known/oauth-authorization-server
  bearer_methods_supported:
  - header
  evidence: '"Sign in with OAuth: Choose OAuth if your app asks for an authentication method. Sign in to Scape in the browser, review the access request and approve it if you trust the app." (https://scape.app/integrations/mcp)'
  flows:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  - urn:ietf:params:oauth:grant-type:token-exchange
  issuer: https://authkit.scape.app
  name: Scape OAuth (AuthKit)
  pkce: S256
  protected_resource_metadata: https://api.v2.scape.app/.well-known/oauth-protected-resource
  registration_endpoint: https://authkit.scape.app/oauth2/register
  scopes:
  - email
  - offline_access
  - openid
  - profile
  type: oauth2
- evidence: '"For a client that requires a custom Authorization header, choose Create API key in Scape MCP settings. Store the key in the client''s secret settings and use it as a Bearer token." (https://scape.app/integrations/mcp)'
  how_to_obtain: Settings -> Apps -> Scape MCP -> Create API key; revoke under API keys.
  name: Scape MCP API key
  scheme: bearer
  type: http
slug: scape-app-authentication
source_filename: scape-app-authentication.yml
source_heading: Authentication Profile
source_url: https://scape.app/integrations/mcp
source_yaml: "name: Scape authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://scape.app/integrations/mcp\nsources:\n- https://scape.app/integrations/mcp\n- https://api.v2.scape.app/.well-known/oauth-protected-resource\n- https://authkit.scape.app/.well-known/oauth-authorization-server\n- https://scape.app/admin-setup/microsoft.md\ndescription: The Scape MCP server (https://api.v2.scape.app/mcp) authenticates with OAuth (browser sign-in to a Scape account, authorization server https://authkit.scape.app, PKCE S256, dynamic client registration) or with a Scape-issued API key sent as a Bearer token. A Scape account with a connected inbox is required; signing in through MCP does not create an account.\nschemes:\n- type: oauth2\n  name: Scape OAuth (AuthKit)\n  evidence: '\"Sign in with OAuth: Choose OAuth if your app asks for an authentication method. Sign in to Scape in the browser, review the access request and approve it if you trust the app.\" (https://scape.app/integrations/mcp)'\n\
  \  issuer: https://authkit.scape.app\n  authorization_server_metadata: https://authkit.scape.app/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://api.v2.scape.app/.well-known/oauth-protected-resource\n  registration_endpoint: https://authkit.scape.app/oauth2/register\n  flows:\n  - authorization_code\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:device_code\n  - urn:ietf:params:oauth:grant-type:token-exchange\n  pkce: S256\n  scopes:\n  - email\n  - offline_access\n  - openid\n  - profile\n  bearer_methods_supported:\n  - header\n- type: http\n  scheme: bearer\n  name: Scape MCP API key\n  evidence: '\"For a client that requires a custom Authorization header, choose Create API key in Scape MCP settings. Store the key in the client''s secret settings and use it as a Bearer token.\" (https://scape.app/integrations/mcp)'\n  how_to_obtain: Settings -> Apps -> Scape MCP -> Create API key; revoke under API keys.\nconsumed_auth:\n  note: Scape itself is\
  \ a CLIENT of Microsoft Graph (and Google) to read users' mailboxes; this is not an authentication scheme of a Scape API. Recorded by the docs extractor from the admin-setup page and kept here for provenance.\n  provider: Microsoft Azure AD / Microsoft Graph\n  docs: https://scape.app/admin-setup/microsoft.md\n  evidence: Scape connects to Outlook through Microsoft Graph.\n  flows:\n  - authorization_code\n  how_to_obtain: Admin consent is granted by an administrator using the provided approval link.\n  scopes:\n  - https://graph.microsoft.com/User.Read\n  - https://graph.microsoft.com/Mail.ReadWrite\n  - https://graph.microsoft.com/Mail.Send\n  - https://graph.microsoft.com/MailboxSettings.ReadWrite\n  - https://graph.microsoft.com/Calendars.ReadWrite\n  - https://graph.microsoft.com/Calendars.ReadWrite.Shared\n  - https://graph.microsoft.com/Contacts.ReadWrite\n  - https://graph.microsoft.com/People.Read\n  - https://graph.microsoft.com/User.ReadBasic.All\n  - https://graph.microsoft.com/Mail.ReadWrite.Shared\n\
  \  - https://graph.microsoft.com/Mail.Send.Shared\n  - offline_access\n  - openid\n  - email\n  - profile\ndocs: https://scape.app/integrations/mcp\n"
source_yaml_url: https://artifacts.apis.io/scape-app/authentication/scape-app-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Email
- Artificial Intelligence
- MCP
- Productivity
- Meetings
- Calendar
---
