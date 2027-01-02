---
anonymous_access: false
api_key_in: []
api_specs:
- filename: lookuplab-io-postman-collection.json
  format: json
  label: LookupLab API
  slug: lookuplab-api
  spec_type: Postman
  url: https://artifacts.apis.io/lookuplab-io/postman/lookuplab-io-postman-collection.json
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: LookupLab Authentication
name_suffix: Authentication
oauth_flows: []
overview: LookupLab declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: LookupLab
provider_slug: lookuplab-io
scheme_count: 3
schemes:
- applies_to: REST API https://lookuplab.io/api/v1
  docs: https://lookuplab.io/docs/
  evidence: Send your key as a Bearer token. Use POST for sensitive inputs so they do not appear in request URLs. Do not put keys in URLs.
  header: Authorization
  in: header
  name: bearerApiKey
  scheme: bearer
  type: http
- applies_to: MCP https://lookuplab.io/api/mcp
  docs: https://lookuplab.io/mcp/
  env_var: LOOKUPLAB_API_KEY
  header: X-API-Key
  in: header
  name: mcpApiKey
  type: apiKey
- applies_to: MCP https://lookuplab.io/api/mcp
  dynamic_client_registration: https://lookuplab.io/oauth/register/
  flows:
    authorizationCode:
      authorizationUrl: https://lookuplab.io/oauth/authorize/
      refreshUrl: https://lookuplab.io/oauth/token/
      scopes:
        lookups:execute: Run lookups against the connected account credits
      tokenUrl: https://lookuplab.io/oauth/token/
  name: mcpOAuth
  note: Read from the anonymous authorization-server metadata; not exercised. The MCP page says a platform administrator must register its exact callback URL before connecting ChatGPT.
  pkce: S256
  revocation: https://lookuplab.io/oauth/revoke/
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: lookuplab-io-authentication
source_filename: lookuplab-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://lookuplab.io/docs/\n- https://lookuplab.io/mcp/\n- https://lookuplab.io/.well-known/oauth-authorization-server\n- https://lookuplab.io/.well-known/oauth-protected-resource\ndocs: https://lookuplab.io/docs/\nsummary: REST API keys are sent as a Bearer token in the Authorization header; keys must not be put in URLs. The MCP server accepts the same key in an X-API-Key header, or OAuth 2.0 (authorization code with PKCE) through a consent page.\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  applies_to: REST API https://lookuplab.io/api/v1\n  evidence: Send your key as a Bearer token. Use POST for sensitive inputs so they do not appear in request URLs. Do not put keys in URLs.\n  docs: https://lookuplab.io/docs/\n- name: mcpApiKey\n  type: apiKey\n  in: header\n  header: X-API-Key\n  applies_to: MCP https://lookuplab.io/api/mcp\n  env_var: LOOKUPLAB_API_KEY\n \
  \ docs: https://lookuplab.io/mcp/\n- name: mcpOAuth\n  type: oauth2\n  applies_to: MCP https://lookuplab.io/api/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://lookuplab.io/oauth/authorize/\n      tokenUrl: https://lookuplab.io/oauth/token/\n      refreshUrl: https://lookuplab.io/oauth/token/\n      scopes:\n        lookups:execute: Run lookups against the connected account credits\n  pkce: S256\n  dynamic_client_registration: https://lookuplab.io/oauth/register/\n  revocation: https://lookuplab.io/oauth/revoke/\n  token_endpoint_auth_methods:\n  - none\n  note: Read from the anonymous authorization-server metadata; not exercised. The MCP page says a platform administrator must register its exact callback URL before connecting ChatGPT.\n"
source_yaml_url: https://artifacts.apis.io/lookuplab-io/authentication/lookuplab-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Phone Validation
- Carrier Lookup
- Email Verification
- IP Geolocation
- DNS
- MCP
- Lead Data Quality
---
