---
anonymous_access: false
api_key_in: []
api_specs:
- filename: dune-xyz-content-api-openapi.yml
  format: yaml
  label: Dune Content API
  slug: dune-xyz-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-content-api-openapi.yml
- filename: dune-xyz-contracts-api-openapi.yml
  format: yaml
  label: Dune Contracts API
  slug: dune-xyz-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-contracts-api-openapi.yml
- filename: dune-xyz-dashboards-api-openapi.yml
  format: yaml
  label: Dune Dashboards API
  slug: dune-xyz-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-dashboards-api-openapi.yml
- filename: dune-xyz-datasets-api-openapi.yml
  format: yaml
  label: Dune Datasets API
  slug: dune-xyz-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-datasets-api-openapi.yml
- filename: dune-xyz-endpoints-api-openapi.yml
  format: yaml
  label: Dune Endpoints API
  slug: dune-xyz-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-endpoints-api-openapi.yml
- filename: dune-xyz-execution-api-openapi.yml
  format: yaml
  label: Dune Execution API
  slug: dune-xyz-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-execution-api-openapi.yml
- filename: dune-xyz-folders-api-openapi.yml
  format: yaml
  label: Dune Folders API
  slug: dune-xyz-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-folders-api-openapi.yml
- filename: dune-xyz-materialized-views-api-openapi.yml
  format: yaml
  label: Dune Materialized Views API
  slug: dune-xyz-materialized-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-materialized-views-api-openapi.yml
- filename: dune-xyz-pipelines-api-openapi.yml
  format: yaml
  label: Dune Pipelines API
  slug: dune-xyz-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-pipelines-api-openapi.yml
- filename: dune-xyz-queries-api-openapi.yml
  format: yaml
  label: Dune Queries API
  slug: dune-xyz-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-queries-api-openapi.yml
- filename: dune-xyz-query-api-openapi.yml
  format: yaml
  label: Dune Query API
  slug: dune-xyz-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-query-api-openapi.yml
- filename: dune-xyz-schedules-api-openapi.yml
  format: yaml
  label: Dune Schedules API
  slug: dune-xyz-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-schedules-api-openapi.yml
- filename: dune-xyz-sql-api-openapi.yml
  format: yaml
  label: Dune Sql API
  slug: dune-xyz-sql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-sql-api-openapi.yml
- filename: dune-xyz-uploads-api-openapi.yml
  format: yaml
  label: Dune Uploads API
  slug: dune-xyz-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-uploads-api-openapi.yml
- filename: dune-xyz-usage-api-openapi.yml
  format: yaml
  label: Dune Usage API
  slug: dune-xyz-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-usage-api-openapi.yml
- filename: dune-xyz-visualizations-api-openapi.yml
  format: yaml
  label: Dune Visualizations API
  slug: dune-xyz-visualizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-visualizations-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Dune Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dune declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Dune
provider_slug: dune-xyz
scheme_count: 3
schemes:
- applies_to: REST API https://api.dune.com/api/v1
  description: To authenticate via the API header, include an `x-dune-api-key` property in your request header.
  in: header
  name: dune-api-key-header
  parameter: X-Dune-Api-Key
  type: apiKey
- description: You can authenticate either with the API header or with query parameter to start making API calls.
  in: query
  name: dune-api-key-query
  note: The OpenAPI declares the query parameter as "API Key, alternative to using the HTTP header X-Dune-Api-Key".
  parameter: api_key
  type: apiKey
- applies_to: Dune MCP https://api.dune.com/mcp/v1
  authorization_server_metadata: https://dune.com/.well-known/oauth-authorization-server/oauth/mcp
  authorization_url: https://dune.com/oauth/mcp/authorize
  client_id_metadata_documents: true
  dynamic_client_registration: true
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://dune.com/oauth/mcp
  jwks_uri: https://dune.com/oauth/mcp/jwks.json
  name: dune-mcp-oauth
  note: The MCP also accepts a Read/Write API key in the x-dune-api-key header (headless and CI use).
  pkce: S256 required
  protected_resource_metadata: https://api.dune.com/.well-known/oauth-protected-resource/mcp/v1
  registration_url: https://dune.com/oauth/mcp/register
  scopes:
  - mcp:dune:full
  source: https://dune.com/docs/docs/agents/mcp.md
  token_endpoint_auth: none (public clients)
  token_url: https://dune.com/oauth/mcp/token
  type: oauth2
slug: dune-xyz-authentication
source_filename: dune-xyz-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://dune.com/docs/api-reference/overview/authentication.md\ndocs: https://dune.com/docs/api-reference/overview/authentication\nschemes:\n- name: dune-api-key-header\n  type: apiKey\n  in: header\n  parameter: X-Dune-Api-Key\n  description: \"To authenticate via the API header, include an `x-dune-api-key` property in your request header.\"\n  applies_to: REST API https://api.dune.com/api/v1\n- name: dune-api-key-query\n  type: apiKey\n  in: query\n  parameter: api_key\n  description: \"You can authenticate either with the API header or with query parameter to start making API calls.\"\n  note: The OpenAPI declares the query parameter as \"API Key, alternative to using the HTTP header X-Dune-Api-Key\".\n- name: dune-mcp-oauth\n  type: oauth2\n  applies_to: Dune MCP https://api.dune.com/mcp/v1\n  source: https://dune.com/docs/docs/agents/mcp.md\n  issuer: https://dune.com/oauth/mcp\n  authorization_url: https://dune.com/oauth/mcp/authorize\n\
  \  token_url: https://dune.com/oauth/mcp/token\n  registration_url: https://dune.com/oauth/mcp/register\n  jwks_uri: https://dune.com/oauth/mcp/jwks.json\n  protected_resource_metadata: https://api.dune.com/.well-known/oauth-protected-resource/mcp/v1\n  authorization_server_metadata: https://dune.com/.well-known/oauth-authorization-server/oauth/mcp\n  grant_types: [authorization_code, refresh_token]\n  pkce: S256 required\n  token_endpoint_auth: none (public clients)\n  dynamic_client_registration: true\n  client_id_metadata_documents: true\n  scopes: ['mcp:dune:full']\n  note: The MCP also accepts a Read/Write API key in the x-dune-api-key header (headless and CI use).\nkey_model:\n  contexts: \"An API key belongs to a specific context, and is either associated with a user account or a team account.\"\n  key_scopes: [Read, Read/Write]\n  creation: \"In order to generate a new API key, go to settings -> API -> create new API key.\"\n  env_var: DUNE_API_KEY\n"
source_yaml_url: https://artifacts.apis.io/dune-xyz/authentication/dune-xyz-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Blockchain
- Onchain Data
- Crypto
- Analytics
- SQL
- Data Warehouse
- Stablecoins
---
