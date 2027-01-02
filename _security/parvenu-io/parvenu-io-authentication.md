---
anonymous_access: false
api_key_in: []
api_specs:
- filename: parvenu-io-free-tools-api-openapi.yml
  format: yaml
  label: Parvenu Free Tools API
  slug: parvenu-io-free-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parvenu-io/openapi/parvenu-io-free-tools-api-openapi.yml
- filename: parvenu-io-identify-website-visitors-api-openapi.yml
  format: yaml
  label: Parvenu Identify Website Visitors API
  slug: parvenu-io-identify-website-visitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parvenu-io/openapi/parvenu-io-identify-website-visitors-api-openapi.yml
- filename: parvenu-io-job-search-schedules-api-openapi.yml
  format: yaml
  label: Parvenu Job Search Schedules API
  slug: parvenu-io-job-search-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parvenu-io/openapi/parvenu-io-job-search-schedules-api-openapi.yml
- filename: parvenu-io-lists-api-openapi.yml
  format: yaml
  label: Parvenu Lists API
  slug: parvenu-io-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parvenu-io/openapi/parvenu-io-lists-api-openapi.yml
- filename: parvenu-io-parvenu-api-account-meta-api-openapi.yml
  format: yaml
  label: Parvenu Parvenu API - Account & Meta API
  slug: parvenu-io-parvenu-api-account-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parvenu-io/openapi/parvenu-io-parvenu-api-account-meta-api-openapi.yml
- filename: parvenu-io-parvenu-api-enrichment-api-openapi.yml
  format: yaml
  label: Parvenu Parvenu API - Enrichment API
  slug: parvenu-io-parvenu-api-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parvenu-io/openapi/parvenu-io-parvenu-api-enrichment-api-openapi.yml
- filename: parvenu-io-parvenu-api-flows-api-openapi.yml
  format: yaml
  label: Parvenu Parvenu API - Flows API
  slug: parvenu-io-parvenu-api-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parvenu-io/openapi/parvenu-io-parvenu-api-flows-api-openapi.yml
- filename: parvenu-io-parvenu-api-icp-api-openapi.yml
  format: yaml
  label: Parvenu Parvenu API - ICP API
  slug: parvenu-io-parvenu-api-icp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parvenu-io/openapi/parvenu-io-parvenu-api-icp-api-openapi.yml
- filename: parvenu-io-parvenu-api-lists-jobs-api-openapi.yml
  format: yaml
  label: Parvenu Parvenu API - Lists & Jobs API
  slug: parvenu-io-parvenu-api-lists-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parvenu-io/openapi/parvenu-io-parvenu-api-lists-jobs-api-openapi.yml
- filename: parvenu-io-parvenu-api-lookups-api-openapi.yml
  format: yaml
  label: Parvenu Parvenu API - Lookups API
  slug: parvenu-io-parvenu-api-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parvenu-io/openapi/parvenu-io-parvenu-api-lookups-api-openapi.yml
- filename: parvenu-io-parvenu-enrichments-api-openapi.yml
  format: yaml
  label: Parvenu Parvenu Enrichments API
  slug: parvenu-io-parvenu-enrichments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parvenu-io/openapi/parvenu-io-parvenu-enrichments-api-openapi.yml
- filename: parvenu-io-parvenu-triggers-api-openapi.yml
  format: yaml
  label: Parvenu Parvenu Triggers API
  slug: parvenu-io-parvenu-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parvenu-io/openapi/parvenu-io-parvenu-triggers-api-openapi.yml
- filename: parvenu-io-privacy-api-openapi.yml
  format: yaml
  label: Parvenu Privacy API
  slug: parvenu-io-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parvenu-io/openapi/parvenu-io-privacy-api-openapi.yml
- filename: parvenu-io-running-enrichments-api-openapi.yml
  format: yaml
  label: Parvenu Running Enrichments API
  slug: parvenu-io-running-enrichments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parvenu-io/openapi/parvenu-io-running-enrichments-api-openapi.yml
- filename: parvenu-io-stop-enrichment-api-openapi.yml
  format: yaml
  label: Parvenu Stop Enrichment API
  slug: parvenu-io-stop-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parvenu-io/openapi/parvenu-io-stop-enrichment-api-openapi.yml
- filename: parvenu-io-website-visitors-api-openapi.yml
  format: yaml
  label: Parvenu Website Visitors API
  slug: parvenu-io-website-visitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parvenu-io/openapi/parvenu-io-website-visitors-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Parvenu Authentication
name_suffix: Authentication
oauth_flows: []
overview: Parvenu declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Parvenu
provider_slug: parvenu-io
scheme_count: 2
schemes:
- description: API key generated in Settings -> API key, sent in the JSON body of each POST request; the key carries the same access as its user account.
  in: body
  missing_key_error: 'validation_error: api_key: Field required'
  name: api_key
  surface: REST API (https://api.parvenu.io/)
  type: apiKey
- authorizationUrl: https://oauth.parvenu.io/authorize
  authorization_server: https://oauth.parvenu.io
  dynamic_client_registration: true
  flow: authorizationCode
  pkce: S256
  scopes:
  - parvenu.read
  - parvenu.write
  source: https://oauth.parvenu.io/.well-known/oauth-authorization-server
  surface: MCP server (https://mcp.parvenu.io/mcp)
  tokenUrl: https://oauth.parvenu.io/token
  type: oauth2
slug: parvenu-io-authentication
source_filename: parvenu-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Parvenu authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://developer.parvenu.io/getting-started/authentication\ndocs: https://developer.parvenu.io/getting-started/authentication\nschemes:\n- type: apiKey\n  in: body\n  name: api_key\n  surface: REST API (https://api.parvenu.io/)\n  description: API key generated in Settings -> API key, sent in the JSON body of each POST request; the key carries the same access as its user account.\n  missing_key_error: 'validation_error: api_key: Field required'\n- type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  surface: MCP server (https://mcp.parvenu.io/mcp)\n  authorization_server: https://oauth.parvenu.io\n  authorizationUrl: https://oauth.parvenu.io/authorize\n  tokenUrl: https://oauth.parvenu.io/token\n  dynamic_client_registration: true\n  scopes:\n  - parvenu.read\n  - parvenu.write\n  source: https://oauth.parvenu.io/.well-known/oauth-authorization-server\nnote: The OpenAPI declares no securitySchemes;\
  \ the api_key appears as a body field on each request schema.\n"
source_yaml_url: https://artifacts.apis.io/parvenu-io/authentication/parvenu-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- B2B Data
- Data Enrichment
- Lead Generation
- Sales Intelligence
- Email Finder
- MCP
- AI Agents
---
