---
anonymous_access: true
api_key_in: []
api_specs:
- filename: bluenoc-io-content-api-openapi.yml
  format: yaml
  label: BlueNOC Content API
  slug: bluenoc-io-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluenoc-io/openapi/bluenoc-io-content-api-openapi.yml
- filename: bluenoc-io-discovery-api-openapi.yml
  format: yaml
  label: BlueNOC Discovery API
  slug: bluenoc-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluenoc-io/openapi/bluenoc-io-discovery-api-openapi.yml
- filename: bluenoc-io-pricing-api-openapi.yml
  format: yaml
  label: BlueNOC Pricing API
  slug: bluenoc-io-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluenoc-io/openapi/bluenoc-io-pricing-api-openapi.yml
- filename: bluenoc-io-product-api-openapi.yml
  format: yaml
  label: BlueNOC Product API
  slug: bluenoc-io-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluenoc-io/openapi/bluenoc-io-product-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: BlueNOC Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: BlueNOC secures its APIs with oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: BlueNOC
provider_slug: bluenoc-io
scheme_count: 2
schemes:
- description: Optional. Tokens are valid only on this public, read-only API and the MCP server.
  flows:
  - flow: clientCredentials
    scopes: 2
    tokenUrl: https://bluenoc.io/oauth/token
  name: oauth2
  sources:
  - openapi/bluenoc-io-openapi.yml
  type: oauth2
- description: Anonymous calls work on every public endpoint (60 requests per minute per IP).
  name: anonymous
  sources:
  - https://bluenoc.io/auth.md
  type: none
slug: bluenoc-io-authentication
source_filename: bluenoc-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://bluenoc.io/auth.md\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://bluenoc.io/oauth/token\n    scopes: 2\n  description: Optional. Tokens are valid only on this public, read-only API and the MCP server.\n  sources:\n  - openapi/bluenoc-io-openapi.yml\n- name: anonymous\n  type: none\n  description: Anonymous calls work on every public endpoint (60 requests per minute per IP).\n  sources:\n  - https://bluenoc.io/auth.md\ndocs: https://bluenoc.io/auth.md\noptional: true\nanonymous_access: The public API, MCP server and A2A agent work without any credentials; authenticating only adds an identity and a larger rate budget.\ntoken_endpoint: https://bluenoc.io/oauth/token\nmetadata:\n- https://bluenoc.io/.well-known/oauth-authorization-server\n- https://bluenoc.io/.well-known/oauth-protected-resource\n\
  grants:\n- client_credentials\n- urn:ietf:params:oauth:grant-type:jwt-bearer (RFC 7523, anonymous agent identity)\nregistration:\n- POST https://bluenoc.io/agent/identity (anonymous agent identity, identity_assertion valid 10 minutes)\n- dynamic client registration for client_credentials (client_name, grant_types)\ntoken:\n  prefix: bnpat_\n  type: Bearer\n  expires_in: 3600\n  revocation: none; tokens are self-contained and expire within the hour\nbearer_methods:\n- header\n"
source_yaml_url: https://artifacts.apis.io/bluenoc-io/authentication/bluenoc-io-authentication.yml
summary_line: oauth2 · 2 schemes
tags:
- Company
- Firewall
- Security Monitoring
- Network Security
- MSP
- Fortinet
- Check Point
- MCP
- Pricing
---
