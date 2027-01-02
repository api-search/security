---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: BrandGene Authentication
name_suffix: Authentication
oauth_flows: []
overview: BrandGene declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: BrandGene
provider_slug: brandgene-io
scheme_count: 1
schemes:
- applies_to: https://brandgene.io/api/mcp/brandgene
  authorizationUrl: https://brandgene.io/api/mcp/brandgene/oauth/authorize
  bearer_methods:
  - header
  client_id_metadata_document: true
  dynamic_client_registration: true
  flow: authorizationCode
  name: BrandGene MCP OAuth
  pkce: S256
  registrationUrl: https://brandgene.io/api/mcp/brandgene/oauth/register
  scopes:
  - brandgene.context.read
  - brandgene.context.write
  - brandgene.generate
  tokenUrl: https://brandgene.io/api/mcp/brandgene/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: brandgene-io-authentication
source_filename: brandgene-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://brandgene.io/.well-known/oauth-authorization-server\n- https://brandgene.io/.well-known/oauth-protected-resource/api/mcp/brandgene\n- https://brandgene.io/brandgene-mcp\ndocs: https://brandgene.io/brandgene-mcp\nschemes:\n- name: BrandGene MCP OAuth\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  authorizationUrl: https://brandgene.io/api/mcp/brandgene/oauth/authorize\n  tokenUrl: https://brandgene.io/api/mcp/brandgene/oauth/token\n  registrationUrl: https://brandgene.io/api/mcp/brandgene/oauth/register\n  token_endpoint_auth_methods:\n  - none\n  bearer_methods:\n  - header\n  scopes:\n  - brandgene.context.read\n  - brandgene.context.write\n  - brandgene.generate\n  dynamic_client_registration: true\n  client_id_metadata_document: true\n  applies_to: https://brandgene.io/api/mcp/brandgene\nsummary:\n  style: OAuth 2.1-style public client (auth code + PKCE S256, no client secret) for the remote MCP server;\
  \ no API\n    keys documented for BrandGene itself.\n  byok: The web app accepts a customer-supplied fal or KIE API key for model billing (pricing page); that is a third-party\n    provider key, not BrandGene API auth.\nnote: Endpoints read from the published metadata only; none of the authorize/token/register endpoints were called.\n"
source_yaml_url: https://artifacts.apis.io/brandgene-io/authentication/brandgene-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Advertising
- Artificial Intelligence
- Image Generation
- E-Commerce
- Marketing
- MCP
- Brand Management
---
