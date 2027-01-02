---
anonymous_access: false
api_key_in: []
api_specs:
- filename: brandextractor-io-openapi-generated.yml
  format: yaml
  label: Brand Extractor API
  slug: brand-extractor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandextractor-io/openapi/_ae-authored/brandextractor-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Brand Extractor Authentication
name_suffix: Authentication
oauth_flows: []
overview: Brand Extractor declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Brand Extractor
provider_slug: brandextractor-io
scheme_count: 2
schemes:
- applies_to:
  - Brand Extractor API
  - Brand Extractor MCP Server
  header: Authorization
  in: header
  key_prefix: bce_
  name: apiKeyBearer
  scheme: bearer
  type: http
- applies_to:
  - Brand Extractor MCP Server
  authorization_url: https://app.brandextractor.io/api/oauth/mcp/authorize
  discovery: https://app.brandextractor.io/.well-known/oauth-authorization-server
  flows:
  - authorization_code
  - refresh_token
  name: mcpOAuth
  pkce: S256
  registration_url: https://app.brandextractor.io/api/oauth/mcp/register
  scopes:
  - mcp
  token_endpoint_auth_methods:
  - none
  token_url: https://app.brandextractor.io/api/oauth/mcp/token
  type: oauth2
slug: brandextractor-io-authentication
source_filename: brandextractor-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.brandextractor.io/docs/\ndocs: https://www.brandextractor.io/docs/\nsummary: 'REST API: Bearer API key (bce_ prefix) in the Authorization header, Starter plan or higher. MCP server: OAuth 2.0 authorization code with PKCE S256 and dynamic client registration, or a Bearer API key for manual clients.'\nschemes:\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  key_prefix: bce_\n  in: header\n  header: Authorization\n  applies_to:\n  - Brand Extractor API\n  - Brand Extractor MCP Server\n- name: mcpOAuth\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  authorization_url: https://app.brandextractor.io/api/oauth/mcp/authorize\n  token_url: https://app.brandextractor.io/api/oauth/mcp/token\n  registration_url: https://app.brandextractor.io/api/oauth/mcp/register\n  token_endpoint_auth_methods:\n  - none\n  scopes:\n  - mcp\n  discovery: https://app.brandextractor.io/.well-known/oauth-authorization-server\n\
  \  applies_to:\n  - Brand Extractor MCP Server\n"
source_yaml_url: https://artifacts.apis.io/brandextractor-io/authentication/brandextractor-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Branding
- Brand Identity
- Marketing
- Artificial Intelligence
- MCP
- Web Extraction
---
