---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vooks-bulk-api-openapi.yml
  format: yaml
  label: Vooks Bulk API
  slug: vooks-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vooks/openapi/vooks-bulk-api-openapi.yml
- filename: vooks-catalog-api-openapi.yml
  format: yaml
  label: Vooks Catalog API
  slug: vooks-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vooks/openapi/vooks-catalog-api-openapi.yml
- filename: vooks-pricing-api-openapi.yml
  format: yaml
  label: Vooks Pricing API
  slug: vooks-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vooks/openapi/vooks-pricing-api-openapi.yml
- filename: vooks-sandbox-api-openapi.yml
  format: yaml
  label: Vooks Sandbox API
  slug: vooks-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vooks/openapi/vooks-sandbox-api-openapi.yml
auth_types: []
description: 'Vooks authentication supports two identity types: anonymous tokens and service authentication via OAuth2.'
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Vooks Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vooks declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Vooks
provider_slug: vooks
scheme_count: 1
schemes:
- authorize_url: https://www.vooks.com/oauth/authorize
  evidence: Server-to-server, with no browser in the loop, use the client credentials grant and go straight to Exchange.
  flows:
  - client_credentials
  - authorization_code
  header: authorization
  how_to_obtain: Register a client via POST https://www.vooks.com/oauth/register, then use client_credentials or authorization_code flow to obtain an access_token.
  location: header
  name: service_auth
  scopes:
  - catalog:read
  - pricing:read
  - catalog:export
  token_url: https://www.vooks.com/oauth/token
  type: oauth2
slug: vooks-authentication
source_filename: vooks-authentication.yml
source_heading: Authentication Profile
source_url: https://www.vooks.com/auth.md
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.vooks.com/auth.md\nsources:\n- https://www.vooks.com/auth.md\ndescription: 'Vooks authentication supports two identity types: anonymous tokens and service authentication via OAuth2.'\nschemes:\n- type: oauth2\n  name: service_auth\n  evidence: Server-to-server, with no browser in the loop, use the client credentials grant and go straight to Exchange.\n  location: header\n  header: authorization\n  flows:\n  - client_credentials\n  - authorization_code\n  token_url: https://www.vooks.com/oauth/token\n  authorize_url: https://www.vooks.com/oauth/authorize\n  scopes:\n  - catalog:read\n  - pricing:read\n  - catalog:export\n  how_to_obtain: Register a client via POST https://www.vooks.com/oauth/register, then use client_credentials or authorization_code flow to obtain\n    an access_token.\ndocs: https://www.vooks.com/auth.md\nnote: 1 extracted row(s) were dropped because\
  \ their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/vooks/authentication/vooks-authentication.yml
summary_line: 1 scheme
tags:
- Company
---
