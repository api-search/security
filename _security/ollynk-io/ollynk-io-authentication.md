---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ollynk-io-catalog-api-openapi.yml
  format: yaml
  label: Ollynk Catalog API
  slug: ollynk-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ollynk-io/openapi/ollynk-io-catalog-api-openapi.yml
- filename: ollynk-io-crm-api-openapi.yml
  format: yaml
  label: Ollynk CRM API
  slug: ollynk-io-crm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ollynk-io/openapi/ollynk-io-crm-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Ollynk Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ollynk secures its APIs with apiKey, http, and oauth2 across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Ollynk
provider_slug: ollynk-io
scheme_count: 4
schemes:
- api: Ollynk Public API
  description: Public per-branch token passed with business_id and branch_id on every Public API call (query string for GET, JSON body for POST). The docs state "The sdk_token is public - it sits in the page and only gives read access to that branch's public catalogue. Each branch has its own." Obtained in the studio's Ollynk admin.
  in: query
  name: sdk_token
  parameter: sdk_token
  sources:
  - https://ollynk.io/en/developers/public-api/
  - https://ollynk.io/llms/api-publica.md
  type: apiKey
- api: Ollynk Public API
  description: Customer token from a Booking SDK session (only for /profile)
  name: customerBearer
  scheme: bearer
  sources:
  - openapi/ollynk-io-openapi.yml
  type: http
- api: Ollynk MCP Server
  authorization_endpoint: https://admin.ollynk.io/oauth/authorize
  code_challenge_methods:
  - S256
  description: The remote MCP server uses OAuth 2.1 with PKCE, dynamic client registration and CIMD; the agent inherits the permissions of the signed-in Ollynk user.
  dynamic_client_registration: true
  flows:
  - authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  name: mcp-oauth
  pkce: true
  registration_endpoint: https://admin.ollynk.io/oauth/register
  scopes:
  - mcp:use
  sources:
  - https://ollynk.io/en/developers/
  - https://ollynk.io/mcp-tools.json
  - https://admin.ollynk.io/.well-known/oauth-authorization-server
  token_endpoint: https://admin.ollynk.io/oauth/token
  type: oauth2
- api: Ollynk REST API
  description: Back-office REST API credentials are issued on request (contacto@ollynk.mx) to Business and Enterprise customers; the scheme is not published.
  name: rest-api-credentials
  sources:
  - https://ollynk.io/en/developers/
  type: unknown
slug: ollynk-io-authentication
source_filename: ollynk-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://ollynk.io/en/developers/public-api/\ndocs: https://ollynk.io/en/developers/public-api/\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\nschemes:\n- name: sdk_token\n  type: apiKey\n  in: query\n  parameter: sdk_token\n  description: Public per-branch token passed with business_id and branch_id on every Public API call (query string for GET, JSON body for POST). The docs state \"The sdk_token is public - it sits in the page and only gives read access to that branch's public catalogue. Each branch has its own.\" Obtained in the studio's Ollynk admin.\n  api: Ollynk Public API\n  sources:\n  - https://ollynk.io/en/developers/public-api/\n  - https://ollynk.io/llms/api-publica.md\n- name: customerBearer\n  type: http\n  scheme: bearer\n  description: Customer token from a Booking SDK session (only for /profile)\n  api: Ollynk Public API\n  sources:\n  - openapi/ollynk-io-openapi.yml\n- name: mcp-oauth\n  type: oauth2\n\
  \  description: The remote MCP server uses OAuth 2.1 with PKCE, dynamic client registration and CIMD; the agent inherits the permissions of the signed-in Ollynk user.\n  api: Ollynk MCP Server\n  flows:\n  - authorizationCode\n  pkce: true\n  dynamic_client_registration: true\n  sources:\n  - https://ollynk.io/en/developers/\n  - https://ollynk.io/mcp-tools.json\n  - https://admin.ollynk.io/.well-known/oauth-authorization-server\n  authorization_endpoint: https://admin.ollynk.io/oauth/authorize\n  token_endpoint: https://admin.ollynk.io/oauth/token\n  registration_endpoint: https://admin.ollynk.io/oauth/register\n  code_challenge_methods:\n  - S256\n  grant_types:\n  - authorization_code\n  - refresh_token\n  scopes:\n  - mcp:use\n- name: rest-api-credentials\n  type: unknown\n  description: Back-office REST API credentials are issued on request (contacto@ollynk.mx) to Business and Enterprise customers; the scheme is not published.\n  api: Ollynk REST API\n  sources:\n  - https://ollynk.io/en/developers/\n"
source_yaml_url: https://artifacts.apis.io/ollynk-io/authentication/ollynk-io-authentication.yml
summary_line: apiKey/http/oauth2 · 4 schemes
tags:
- Company
- Fitness
- Wellness
- Booking
- Scheduling
- Membership
- Studio Management
- MCP
- Latin America
- Mexico
---
