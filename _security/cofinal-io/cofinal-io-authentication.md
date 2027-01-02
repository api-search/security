---
anonymous_access: true
api_key_in: []
api_specs:
- filename: cofinal-io-pricing-api-openapi.yml
  format: yaml
  label: Cofinal Pricing API
  slug: cofinal-io-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cofinal-io/openapi/cofinal-io-pricing-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Cofinal Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cofinal declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Cofinal
provider_slug: cofinal-io
scheme_count: 2
schemes:
- applies_to: Pricing quote API (GET https://cofinal.io/api/pricing/quote)
  name: none
  note: The OpenAPI declares no securitySchemes; the quote endpoint answered 200 to an anonymous GET.
  type: none
- applies_to: Cofinal MCP server (https://account.cofinal.io/mcp)
  bearer_methods:
  - header
  client_types: public clients only, no client secret
  flows:
    authorizationCode:
      authorizationUrl: https://account.cofinal.io/oauth/authorize
      refreshUrl: https://account.cofinal.io/oauth/token
      scopes:
        read: every tool that reads
        write: tools that change the account; brings read with it
      tokenUrl: https://account.cofinal.io/oauth/token
  name: oauth2
  pkce: S256 required
  registration:
  - client_id_metadata_document
  - https://account.cofinal.io/oauth/register
  resource_indicator: https://account.cofinal.io/mcp
  revocation: https://account.cofinal.io/oauth/revoke
  token_lifetimes: Access tokens last 1 hour. Refresh tokens last 60 days and rotate on every use.
  type: oauth2
slug: cofinal-io-authentication
source_filename: cofinal-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://cofinal.io/auth.md\n- https://account.cofinal.io/.well-known/oauth-authorization-server\n- https://cofinal.io/api/pricing/openapi.yaml\ndocs: https://cofinal.io/auth.md\nschemes:\n- name: none\n  type: none\n  applies_to: Pricing quote API (GET https://cofinal.io/api/pricing/quote)\n  note: The OpenAPI declares no securitySchemes; the quote endpoint answered 200 to an anonymous GET.\n- name: oauth2\n  type: oauth2\n  applies_to: Cofinal MCP server (https://account.cofinal.io/mcp)\n  flows:\n    authorizationCode:\n      authorizationUrl: https://account.cofinal.io/oauth/authorize\n      tokenUrl: https://account.cofinal.io/oauth/token\n      refreshUrl: https://account.cofinal.io/oauth/token\n      scopes:\n        read: every tool that reads\n        write: tools that change the account; brings read with it\n  pkce: S256 required\n  client_types: public clients only, no client secret\n  registration:\n  - client_id_metadata_document\n\
  \  - https://account.cofinal.io/oauth/register\n  revocation: https://account.cofinal.io/oauth/revoke\n  resource_indicator: https://account.cofinal.io/mcp\n  token_lifetimes: Access tokens last 1 hour. Refresh tokens last 60 days and rotate on every use.\n  bearer_methods:\n  - header\n"
source_yaml_url: https://artifacts.apis.io/cofinal-io/authentication/cofinal-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Fulfillment
- Warehousing
- Logistics
- E-Commerce
- Shopify
- Shipping
- MCP
- Denmark
---
