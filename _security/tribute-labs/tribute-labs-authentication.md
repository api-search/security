---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tribute-labs-openapi-generated.yml
  format: yaml
  label: Tribute Labs API
  slug: tribute-labs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tribute-labs/openapi/_ae-authored/tribute-labs-openapi-generated.yml
auth_types: []
description: Authentication for Tribute Labs' ADIN surfaces. Replaces an earlier file that described the Luma events API (docs.luma.com) — Luma only hosts Tribute Labs' event calendar and is a different company. ADIN publishes no API reference; the only documented call is the homepage example for the ADIN API, which sends an x-api-key header ("$ADIN_API_KEY"). Keys are for approved ADIN members; the site does not say how a key is issued. The ADIN MCP server is OAuth 2.0 protected, read from the provider's published protected-resource and authorization-server metadata.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Tribute Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tribute Labs declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Tribute Labs
provider_slug: tribute-labs
scheme_count: 2
schemes:
- api: tribute-labs:adin-api
  evidence: 'curl -X POST https://adin.online/api/external/submit -H "x-api-key: $ADIN_API_KEY"'
  header: x-api-key
  how_to_obtain: Not documented; the homepage offers the API to approved ADIN members ("Once you’re approved").
  location: header
  name: ADIN API key
  type: apiKey
- api: tribute-labs:adin-mcp
  client_id_metadata_document_supported: true
  dynamic_client_registration: https://adin.online/api/oauth/register
  evidence: https://adin.online/.well-known/oauth-authorization-server (HTTP 200, application/json)
  flows:
    authorizationCode:
      authorizationUrl: https://adin.online/oauth/authorize
      refreshUrl: https://adin.online/api/oauth/token
      tokenUrl: https://adin.online/api/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  name: ADIN MCP OAuth
  pkce: S256
  scopes:
  - mcp:access
  - mcp:submit
  - mcp:admin
  - mcp:investor:read
  - mcp:scout:read
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: tribute-labs-authentication
source_filename: tribute-labs-authentication.yml
source_heading: Authentication Profile
source_url: https://adin.online/
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://adin.online/\nsources:\n- https://adin.online/\n- https://adin.online/.well-known/oauth-protected-resource\n- https://adin.online/.well-known/oauth-authorization-server\ndescription: >-\n  Authentication for Tribute Labs' ADIN surfaces. Replaces an earlier file that described the Luma\n  events API (docs.luma.com) — Luma only hosts Tribute Labs' event calendar and is a different company.\n  ADIN publishes no API reference; the only documented call is the homepage example for the ADIN API,\n  which sends an x-api-key header (\"$ADIN_API_KEY\"). Keys are for approved ADIN members; the site does\n  not say how a key is issued. The ADIN MCP server is OAuth 2.0 protected, read from the provider's\n  published protected-resource and authorization-server metadata.\nschemes:\n- name: ADIN API key\n  type: apiKey\n  location: header\n  header: x-api-key\n  api: tribute-labs:adin-api\n  evidence: 'curl -X POST https://adin.online/api/external/submit\
  \ -H \"x-api-key: $ADIN_API_KEY\"'\n  how_to_obtain: Not documented; the homepage offers the API to approved ADIN members (\"Once you’re approved\").\n- name: ADIN MCP OAuth\n  type: oauth2\n  api: tribute-labs:adin-mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://adin.online/oauth/authorize\n      tokenUrl: https://adin.online/api/oauth/token\n      refreshUrl: https://adin.online/api/oauth/token\n  grant_types: [authorization_code, refresh_token]\n  pkce: S256\n  token_endpoint_auth_methods: [none]\n  dynamic_client_registration: https://adin.online/api/oauth/register\n  client_id_metadata_document_supported: true\n  scopes: [mcp:access, mcp:submit, mcp:admin, mcp:investor:read, mcp:scout:read]\n  evidence: https://adin.online/.well-known/oauth-authorization-server (HTTP 200, application/json)\ndocs: https://adin.online/\n"
source_yaml_url: https://artifacts.apis.io/tribute-labs/authentication/tribute-labs-authentication.yml
summary_line: 2 schemes
tags:
- Company
- DAOs
- Decentralized Autonomous Organizations
- AI Agents
- Venture Capital
- Blockchain
- Web3
---
