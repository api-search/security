---
anonymous_access: false
api_key_in: []
api_specs:
- filename: findyourcareer-io-openapi-generated.yml
  format: yaml
  label: Find Your Career Job Search API
  slug: job-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findyourcareer-io/openapi/_ae-authored/findyourcareer-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Find Your Career Authentication
name_suffix: Authentication
oauth_flows: []
overview: Find Your Career declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Find Your Career
provider_slug: findyourcareer-io
scheme_count: 3
schemes:
- applies_to: Job Search API (https://findyourcareer.io/api/v1)
  description: Create a key in the dashboard and send it as a bearer token, or in an X-API-Key header.
  header: Authorization
  name: bearer
  scheme: bearer
  type: http
- applies_to: Job Search API (https://findyourcareer.io/api/v1)
  description: The same API key sent in an X-API-Key header.
  header: X-API-Key
  in: header
  name: apiKeyHeader
  type: apiKey
- applies_to: Find Your Career MCP Server (https://findyourcareer.io/mcp)
  authorization_server: https://clerk.findyourcareer.io
  bearer_methods:
  - header
  metadata: https://clerk.findyourcareer.io/.well-known/oauth-authorization-server
  name: oauth2
  protected_resource_metadata: https://findyourcareer.io/.well-known/oauth-protected-resource
  scopes:
  - fyc:jobs:read
  - fyc:usage:read
  type: oauth2
slug: findyourcareer-io-authentication
source_filename: findyourcareer-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://findyourcareer.io/job-search-api/docs\n- https://findyourcareer.io/.well-known/oauth-protected-resource\ndocs: https://findyourcareer.io/job-search-api/docs\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  applies_to: Job Search API (https://findyourcareer.io/api/v1)\n  description: 'Create a key in the dashboard and send it as a bearer token, or in an X-API-Key header.'\n  header: Authorization\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  header: X-API-Key\n  applies_to: Job Search API (https://findyourcareer.io/api/v1)\n  description: The same API key sent in an X-API-Key header.\n- name: oauth2\n  type: oauth2\n  applies_to: Find Your Career MCP Server (https://findyourcareer.io/mcp)\n  authorization_server: https://clerk.findyourcareer.io\n  metadata: https://clerk.findyourcareer.io/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://findyourcareer.io/.well-known/oauth-protected-resource\n\
  \  scopes: [fyc:jobs:read, fyc:usage:read]\n  bearer_methods: [header]\nkey_management:\n  issuance: https://findyourcareer.io/developers\n  shown_once: true\n  max_keys_per_account: 10\n  revocation: per key, in the dashboard\n  note: 'Keys are secrets. Keep them out of browsers, apps and repositories: anyone with a key can use your allowance.'\n"
source_yaml_url: https://artifacts.apis.io/findyourcareer-io/authentication/findyourcareer-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Job
- Job Search
- Recruiting
- Labor Market Data
- MCP
---
