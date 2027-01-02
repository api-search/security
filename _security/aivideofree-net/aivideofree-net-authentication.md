---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AI Video Free Authentication
name_suffix: Authentication
oauth_flows: []
overview: AI Video Free declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: AI Video Free
provider_slug: aivideofree-net
scheme_count: 2
schemes:
- applies_to: https://aivideofree.net/mcp
  authorization_server: https://aivideofree.net
  flows:
  - authorization_code
  - refresh_token
  metadata: https://aivideofree.net/.well-known/oauth-authorization-server
  note: User approves each assistant once on a consent screen; revoke under Settings -> Connected apps.
  protected_resource_metadata: https://aivideofree.net/.well-known/oauth-protected-resource
  scopes:
  - openid
  - profile
  - email
  - offline_access
  type: oauth2
- applies_to: https://aivideofree.net/mcp
  in: header
  name: Authorization
  note: 'Server card: "or an API key from /settings/apikeys" (account page, not probed).'
  type: apiKey
slug: aivideofree-net-authentication
source_filename: aivideofree-net-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: AI Video Free authentication\ngenerated: '2026-12-21'\nmethod: searched\nsource: https://aivideofree.net/mcp/server-card\ndocs: https://aivideofree.net/mcp-server\nschemes:\n- type: oauth2\n  flows: [authorization_code, refresh_token]\n  authorization_server: https://aivideofree.net\n  metadata: https://aivideofree.net/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://aivideofree.net/.well-known/oauth-protected-resource\n  scopes: [openid, profile, email, offline_access]\n  applies_to: https://aivideofree.net/mcp\n  note: User approves each assistant once on a consent screen; revoke under Settings -> Connected apps.\n- type: apiKey\n  in: header\n  name: Authorization\n  applies_to: https://aivideofree.net/mcp\n  note: 'Server card: \"or an API key from /settings/apikeys\" (account page, not probed).'\n"
source_yaml_url: https://artifacts.apis.io/aivideofree-net/authentication/aivideofree-net-authentication.yml
summary_line: 2 schemes
tags:
- AI Video
- Video Generation
- Photo to Video
- Credit
---
