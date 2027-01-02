---
anonymous_access: true
api_key_in: []
api_specs:
- filename: exgo-io-ai-api-openapi.yml
  format: yaml
  label: EX & GO AI API
  slug: exgo-io-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exgo-io/openapi/exgo-io-ai-api-openapi.yml
- filename: exgo-io-categories-api-openapi.yml
  format: yaml
  label: EX & GO Categories API
  slug: exgo-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exgo-io/openapi/exgo-io-categories-api-openapi.yml
- filename: exgo-io-listings-api-openapi.yml
  format: yaml
  label: EX & GO Listings API
  slug: exgo-io-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exgo-io/openapi/exgo-io-listings-api-openapi.yml
- filename: exgo-io-live-api-openapi.yml
  format: yaml
  label: EX & GO Live API
  slug: exgo-io-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exgo-io/openapi/exgo-io-live-api-openapi.yml
- filename: exgo-io-me-api-openapi.yml
  format: yaml
  label: EX & GO Me API
  slug: exgo-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exgo-io/openapi/exgo-io-me-api-openapi.yml
- filename: exgo-io-partner-api-openapi.yml
  format: yaml
  label: EX & GO Partner API
  slug: exgo-io-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exgo-io/openapi/exgo-io-partner-api-openapi.yml
- filename: exgo-io-suggest-api-openapi.yml
  format: yaml
  label: EX & GO Suggest API
  slug: exgo-io-suggest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exgo-io/openapi/exgo-io-suggest-api-openapi.yml
auth_types:
- http
- oauth2
- none
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: EX & GO Authentication
name_suffix: Authentication
oauth_flows: []
overview: EX & GO secures its APIs with http, oauth2, and none across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: EX & GO
provider_slug: exgo-io
scheme_count: 3
schemes:
- applies_to: REST API v1 writes and account reads
  description: Reads are public; writes need a Bearer API token from your cabinet (/cabinet/api).
  name: bearer
  scheme: bearer
  sources:
  - openapi/exgo-io-openapi.yml
  token_issuance: Personal API tokens are created in the account cabinet (https://exgo.io/cabinet/api).
  type: http
- applies_to: MCP server https://exgo.io/mcp
  description: Standard OAuth 2.1 with PKCE and dynamic client registration; no password is shared with the assistant. Revoke access any time in your EX & GO account under API tokens.
  flows:
    authorizationCode:
      authorizationUrl: https://exgo.io/oauth/authorize
      pkce: S256
      registrationUrl: https://exgo.io/oauth/register
      scopes:
      - listings:read
      - listings:write
      - partner:read
      tokenUrl: https://exgo.io/oauth/token
      token_endpoint_auth_methods:
      - none
  name: mcp-oauth
  sources:
  - https://exgo.io/.well-known/oauth-authorization-server
  - https://exgo.io/ai-connector.html
  type: oauth2
- applies_to: MCP server https://exgo.io/mcp/public
  description: read-only, no sign-in
  name: mcp-public
  sources:
  - https://exgo.io/llms.txt
  type: none
slug: exgo-io-authentication
source_filename: exgo-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- openapi/exgo-io-openapi.yml\n- https://exgo.io/ai-connector.html\n- https://exgo.io/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - http\n  - oauth2\n  - none\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/exgo-io-openapi.yml\n  applies_to: REST API v1 writes and account reads\n  description: Reads are public; writes need a Bearer API token from your cabinet (/cabinet/api).\n  token_issuance: Personal API tokens are created in the account cabinet (https://exgo.io/cabinet/api).\n- name: mcp-oauth\n  type: oauth2\n  applies_to: MCP server https://exgo.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://exgo.io/oauth/authorize\n      tokenUrl: https://exgo.io/oauth/token\n      registrationUrl: https://exgo.io/oauth/register\n      pkce: S256\n      token_endpoint_auth_methods:\n      - none\n      scopes:\n      - listings:read\n      - listings:write\n\
  \      - partner:read\n  description: Standard OAuth 2.1 with PKCE and dynamic client registration; no password is shared with the assistant. Revoke access any time in your EX & GO account under API tokens.\n  sources:\n  - https://exgo.io/.well-known/oauth-authorization-server\n  - https://exgo.io/ai-connector.html\n- name: mcp-public\n  type: none\n  applies_to: MCP server https://exgo.io/mcp/public\n  description: read-only, no sign-in\n  sources:\n  - https://exgo.io/llms.txt\ndocs: https://exgo.io/ai-connector.html\n"
source_yaml_url: https://artifacts.apis.io/exgo-io/authentication/exgo-io-authentication.yml
summary_line: http/oauth2/none · 3 schemes
tags:
- Company
- Classifieds
- Marketplace
- E-Commerce
- Listings
- MCP
- Ukraine
- Europe
---
