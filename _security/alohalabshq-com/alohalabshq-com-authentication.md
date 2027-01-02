---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Dial by Aloha Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dial by Aloha Labs declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Dial by Aloha Labs
provider_slug: alohalabshq-com
scheme_count: 2
schemes:
- applies_to:
  - https://aloha-dial-api.onrender.com/v1
  - https://aloha-dial-api.onrender.com/mcp
  evidence: '"send a Dial API key as Authorization: Bearer ad_live_…" (https://aloha-dial-api.onrender.com/docs)'
  format: Bearer ad_live_...
  header: Authorization
  name: Dial API key
  scheme: bearer
  type: http
- access_token_lifetime: access tokens expire within an hour (privacy policy)
  dynamic_client_registration: https://aloha-dial-api.onrender.com/register
  flows:
    authorizationCode:
      authorizationUrl: https://aloha-dial-api.onrender.com/authorize
      refreshUrl: https://aloha-dial-api.onrender.com/token
      tokenUrl: https://aloha-dial-api.onrender.com/token
  metadata: https://aloha-dial-api.onrender.com/.well-known/oauth-authorization-server
  name: Dial OAuth
  pkce: S256
  protected_resource: https://aloha-dial-api.onrender.com/.well-known/oauth-protected-resource
  revocation_endpoint: https://aloha-dial-api.onrender.com/revoke
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: alohalabshq-com-authentication
source_filename: alohalabshq-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://aloha-dial-api.onrender.com/docs\ndocs: https://aloha-dial-api.onrender.com/docs\nsummary: 'Dial accepts a Dial API key sent as a Bearer token or an OAuth 2.0 access token (used by MCP clients such as Claude). The /mcp/agent MCP endpoint needs no sign-in: the agent calls sign_up and passes the returned key as api_key to each tool.'\nschemes:\n- type: http\n  scheme: bearer\n  name: Dial API key\n  header: Authorization\n  format: Bearer ad_live_...\n  evidence: '\"send a Dial API key as Authorization: Bearer ad_live_…\" (https://aloha-dial-api.onrender.com/docs)'\n  applies_to:\n  - https://aloha-dial-api.onrender.com/v1\n  - https://aloha-dial-api.onrender.com/mcp\n- type: oauth2\n  name: Dial OAuth\n  flows:\n    authorizationCode:\n      authorizationUrl: https://aloha-dial-api.onrender.com/authorize\n      tokenUrl: https://aloha-dial-api.onrender.com/token\n      refreshUrl: https://aloha-dial-api.onrender.com/token\n\
  \  pkce: S256\n  token_endpoint_auth_methods:\n  - none\n  dynamic_client_registration: https://aloha-dial-api.onrender.com/register\n  revocation_endpoint: https://aloha-dial-api.onrender.com/revoke\n  access_token_lifetime: access tokens expire within an hour (privacy policy)\n  metadata: https://aloha-dial-api.onrender.com/.well-known/oauth-authorization-server\n  protected_resource: https://aloha-dial-api.onrender.com/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/alohalabshq-com/authentication/alohalabshq-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Telephony
- Phone Numbers
- SMS
- Verification Codes
- AI Agents
- MCP
- Voice
---
