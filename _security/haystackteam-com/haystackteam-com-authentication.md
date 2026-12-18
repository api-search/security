---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Haystack Authentication
name_suffix: Authentication
oauth_flows: []
overview: Haystack declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Haystack
provider_slug: haystackteam-com
scheme_count: 3
schemes:
- api: haystackteam-com:haystack-public-api
  description: Once it's enabled, an admin can find your company's API key in the Admin Console under the Public API tab. Each request uses that key along with the Haystack User ID of the person making the request, which you can find in their profile URL.
  name: Public API key + user ID
  note: Header/parameter names are not public; full technical documentation is shared only with customers who buy the Public API add-on.
  source: https://support.haystackteam.com/en/using-the-haystack-api
  type: apiKey
- api: haystackteam-com:haystack-mcp
  client_registration: 'If your platform registers automatically: Leave the client ID and secret blank. Haystack recognizes the platform without any setup from us. If your platform asks for a client ID and secret: Contact your CSM'
  flows:
    authorizationCode:
      authorizationUrl: https://haystack-oauth2.haystack.so/oauth/authorize
      refreshUrl: https://haystack-oauth2.haystack.so/oauth/token
      scopes:
        haystack.search: search only
        haystack.write: also create posts and pages
      tokenUrl: https://haystack-oauth2.haystack.so/oauth/token
  name: Haystack MCP OAuth 2.0
  note: Flow type is not named on the page; authorization + token URLs indicate an authorization-code style flow. Per-user sign-in ("Every user connects with their own Haystack account through a secure sign-in. No shared keys.").
  source: https://support.haystackteam.com/en/connecting-haystack-to-custom-mcp-connectors-via-oauth-2.0
  type: oauth2
- api: haystackteam-com:haystack-scim
  description: Token generated in the Haystack Admin Console (User Provision & Login → Generate a new token), sent by Okta with Authentication Mode "HTTP Header".
  name: SCIM bearer token
  source: https://support.haystackteam.com/en/setting-up-okta-scim-for-seamless-user-updates
  type: http
slug: haystackteam-com-authentication
source_filename: haystackteam-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://support.haystackteam.com/en/connecting-haystack-to-custom-mcp-connectors-via-oauth-2.0\ndocs: https://support.haystackteam.com/en/connecting-haystack-to-custom-mcp-connectors-via-oauth-2.0\nschemes:\n- name: Public API key + user ID\n  api: haystackteam-com:haystack-public-api\n  type: apiKey\n  description: Once it's enabled, an admin can find your company's API key in the Admin Console under the Public API tab. Each request uses that key along with the Haystack User ID of the person making\n    the request, which you can find in their profile URL.\n  note: Header/parameter names are not public; full technical documentation is shared only with customers who buy the Public API add-on.\n  source: https://support.haystackteam.com/en/using-the-haystack-api\n- name: Haystack MCP OAuth 2.0\n  api: haystackteam-com:haystack-mcp\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://haystack-oauth2.haystack.so/oauth/authorize\n\
  \      tokenUrl: https://haystack-oauth2.haystack.so/oauth/token\n      refreshUrl: https://haystack-oauth2.haystack.so/oauth/token\n      scopes:\n        haystack.search: search only\n        haystack.write: also create posts and pages\n  client_registration: 'If your platform registers automatically: Leave the client ID and secret blank. Haystack recognizes the platform without any setup from us. If your platform asks for a client ID\n    and secret: Contact your CSM'\n  note: Flow type is not named on the page; authorization + token URLs indicate an authorization-code style flow. Per-user sign-in (\"Every user connects with their own Haystack account through a secure\n    sign-in. No shared keys.\").\n  source: https://support.haystackteam.com/en/connecting-haystack-to-custom-mcp-connectors-via-oauth-2.0\n- name: SCIM bearer token\n  api: haystackteam-com:haystack-scim\n  type: http\n  description: Token generated in the Haystack Admin Console (User Provision & Login → Generate a new\
  \ token), sent by Okta with Authentication Mode \"HTTP Header\".\n  source: https://support.haystackteam.com/en/setting-up-okta-scim-for-seamless-user-updates\ndocs_pages:\n- https://support.haystackteam.com/en/using-the-haystack-api\n- https://support.haystackteam.com/en/connecting-haystack-to-custom-mcp-connectors-via-oauth-2.0\n- https://support.haystackteam.com/en/setting-up-okta-scim-for-seamless-user-updates\n"
source_yaml_url: https://artifacts.apis.io/haystackteam-com/authentication/haystackteam-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Intranet
- Internal Communications
- Employee Experience
- Knowledge Management
- Employee Directory
- HR Technology
---
