---
anonymous_access: false
api_key_in: []
api_specs:
- filename: linkjolt-io-openapi-generated.yml
  format: yaml
  label: LinkJolt API
  slug: linkjolt-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkjolt-io/openapi/_ae-authored/linkjolt-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: LinkJolt Authentication
name_suffix: Authentication
oauth_flows: []
overview: LinkJolt declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: LinkJolt
provider_slug: linkjolt-io
scheme_count: 3
schemes:
- docs: https://www.linkjolt.io/developers
  format: lj_pk_...
  header: Authorization
  in: header
  name: apiKeyBearer
  permissions:
  - read
  - write
  - setup
  - Manage payouts
  scheme: bearer
  surface: rest+mcp
  type: http
- docs: https://www.linkjolt.io/developers/mcp
  header: X-Api-Key
  in: header
  name: apiKeyHeader
  surface: mcp
  type: apiKey
- client_id_metadata_document_supported: true
  docs: https://www.linkjolt.io/developers/mcp
  flows:
    authorizationCode:
      authorizationUrl: https://www.linkjolt.io/oauth/authorize
      scopes:
        mcp: MCP server access
      tokenUrl: https://www.linkjolt.io/api/oauth/token
  metadata: https://api.linkjolt.io/.well-known/oauth-authorization-server
  name: oauth2
  pkce: S256
  registration_endpoint: https://www.linkjolt.io/api/oauth/register
  surface: mcp
  token_lifetime: An access key lasts one hour and is renewed for up to 90 days at a time
  type: oauth2
slug: linkjolt-io-authentication
source_filename: linkjolt-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://www.linkjolt.io/developers\ndocs: https://www.linkjolt.io/developers\nsummary: 'REST API: Bearer API key (lj_pk_...) in the Authorization header, scoped to the merchant account; live and test\n  keys; key permissions read, write and setup, with money actions needing the \"Manage payouts\" permission. MCP server: OAuth\n  2.0 authorization code + PKCE (S256) with dynamic client registration and Client ID Metadata Documents, or the same API\n  key as a Bearer / X-Api-Key header.'\nschemes:\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: lj_pk_...\n  surface: rest+mcp\n  permissions:\n  - read\n  - write\n  - setup\n  - Manage payouts\n  docs: https://www.linkjolt.io/developers\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  header: X-Api-Key\n  surface: mcp\n  docs: https://www.linkjolt.io/developers/mcp\n- name: oauth2\n  type: oauth2\n  surface: mcp\n  flows:\n\
  \    authorizationCode:\n      authorizationUrl: https://www.linkjolt.io/oauth/authorize\n      tokenUrl: https://www.linkjolt.io/api/oauth/token\n      scopes:\n        mcp: MCP server access\n  pkce: S256\n  registration_endpoint: https://www.linkjolt.io/api/oauth/register\n  client_id_metadata_document_supported: true\n  token_lifetime: An access key lasts one hour and is renewed for up to 90 days at a time\n  metadata: https://api.linkjolt.io/.well-known/oauth-authorization-server\n  docs: https://www.linkjolt.io/developers/mcp\n"
source_yaml_url: https://artifacts.apis.io/linkjolt-io/authentication/linkjolt-io-authentication.yml
summary_line: 3 schemes
tags:
- Affiliate Marketing
- Referral Programs
- Partner Programs
- Software-as-a-Service
- Payments
- Commissions
- MCP
- Webhook
---
