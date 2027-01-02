---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Workweek Authentication
name_suffix: Authentication
oauth_flows: []
overview: Workweek declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Workweek
provider_slug: workweek
scheme_count: 1
schemes:
- applies_to: https://community.workweek.com/mcp
  authorization_response_iss_parameter_supported: true
  bearer_methods_supported:
  - header
  client_id_metadata_document_supported: true
  flows:
    authorizationCode:
      authorizationUrl: https://community.workweek.com/oauth/authorize
      refreshUrl: https://community.workweek.com/oauth/token
      revocationUrl: https://community.workweek.com/oauth/revoke
      tokenUrl: https://community.workweek.com/oauth/token
  grant_types_supported:
  - authorization_code
  - refresh_token
  issuer: https://community.workweek.com
  name: workweek-oauth2
  pkce:
    required_methods:
    - S256
  response_types_supported:
  - code
  scopes: scopes/workweek-scopes.yml
  token_endpoint_auth_methods_supported:
  - none
  type: oauth2
slug: workweek-authentication
source_filename: workweek-authentication.yml
source_heading: Authentication Profile
source_url:
  status: 200
  url: https://community.workweek.com/.well-known/oauth-protected-resource
source_yaml: "name: Workweek authentication\ngenerated: '2026-12-25'\nmethod: probed\nsource: https://community.workweek.com/.well-known/oauth-protected-resource\nsources:\n- url: https://community.workweek.com/.well-known/oauth-protected-resource\n  status: 200\n- url: https://community.workweek.com/.well-known/oauth-authorization-server\n  status: 200\nnote: No public REST/OpenAPI contract and no developer docs page about authentication was found. This profile comes\n  from the provider's published RFC 9728 protected-resource metadata and RFC 8414 authorization-server metadata\n  for its remote MCP server (the \"AI connector\"). The token, authorize and revoke endpoints were read from metadata\n  only and never called.\nschemes:\n- name: workweek-oauth2\n  type: oauth2\n  applies_to: https://community.workweek.com/mcp\n  bearer_methods_supported: [header]\n  issuer: https://community.workweek.com\n  flows:\n    authorizationCode:\n      authorizationUrl: https://community.workweek.com/oauth/authorize\n\
  \      tokenUrl: https://community.workweek.com/oauth/token\n      refreshUrl: https://community.workweek.com/oauth/token\n      revocationUrl: https://community.workweek.com/oauth/revoke\n  grant_types_supported: [authorization_code, refresh_token]\n  response_types_supported: [code]\n  pkce: {required_methods: [S256]}\n  token_endpoint_auth_methods_supported: [none]\n  client_id_metadata_document_supported: true\n  authorization_response_iss_parameter_supported: true\n  scopes: scopes/workweek-scopes.yml\n"
source_yaml_url: https://artifacts.apis.io/workweek/authentication/workweek-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Media
- Newsletters
- Podcasts
- Creator Economy
- B2B Advertising
- Professional Communities
---
