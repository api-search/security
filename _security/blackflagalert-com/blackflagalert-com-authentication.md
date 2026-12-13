---
anonymous_access: false
api_key_in: []
api_specs:
- filename: blackflagalert-com-open-api-api-openapi.yml
  format: yaml
  label: Black Flag Alert Open API
  slug: blackflagalert-com-open-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blackflagalert-com/openapi/blackflagalert-com-open-api-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: Black Flag Alert Authentication
name_suffix: Authentication
oauth_flows: []
overview: Black Flag Alert declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Black Flag Alert
provider_slug: blackflagalert-com
scheme_count: 2
schemes:
- applies_to: https://blackflagalert.com/api/mcp
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  dynamic_client_registration: RFC 7591
  flows:
    authorizationCode:
      authorizationUrl: https://blackflagalert.com/oauth/authorize
      scopes:
      - company:read
      - search:read
      - batch:read
      - contacts:read
      tokenUrl: https://blackflagalert.com/oauth/token
  issuer: https://blackflagalert.com
  name: oauth2
  pkce:
  - S256
  registration_endpoint: https://blackflagalert.com/oauth/register
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  type: oauth2
- applies_to: Open API v2 and MCP tool calls
  name: api-key
  note: Self-serve trial key per https://blackflagalert.com/developers (existing profile finding, 2026-12-06).
  type: apiKey
slug: blackflagalert-com-authentication
source_filename: blackflagalert-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: https://blackflagalert.com/.well-known/oauth-authorization-server (200 application/json, 2026-12-07); https://blackflagalert.com/.well-known/oauth-protected-resource (200 application/json, 2026-12-07)\ndocs: https://blackflagalert.com/developers\nsummary: Provider-published OAuth 2.1 discovery for the remote MCP server (RFC 9728 protected-resource metadata naming https://blackflagalert.com as authorization server; RFC 8414 authorization-server metadata with authorization code + PKCE S256 and RFC 7591 dynamic client registration, plus client ID metadata documents). The Open API v2 uses a self-serve API key per the developer docs; the OpenAPI declares no securitySchemes. Token, authorize and register endpoints were read from metadata only and were not called.\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://blackflagalert.com/api/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://blackflagalert.com/oauth/authorize\n\
  \      tokenUrl: https://blackflagalert.com/oauth/token\n      scopes: [company:read, search:read, batch:read, contacts:read]\n  pkce: [S256]\n  registration_endpoint: https://blackflagalert.com/oauth/register\n  dynamic_client_registration: RFC 7591\n  client_id_metadata_document_supported: true\n  token_endpoint_auth_methods: [none, client_secret_post]\n  bearer_methods: [header]\n  issuer: https://blackflagalert.com\n- name: api-key\n  type: apiKey\n  applies_to: Open API v2 and MCP tool calls\n  note: Self-serve trial key per https://blackflagalert.com/developers (existing profile finding, 2026-12-06).\n"
source_yaml_url: https://artifacts.apis.io/blackflagalert-com/authentication/blackflagalert-com-authentication.yml
summary_line: 2 schemes
tags:
- Credit Intelligence
- Company Data
- Risk Scoring
- UK Companies
- Financial Services
---
