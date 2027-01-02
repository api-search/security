---
anonymous_access: false
api_key_in: []
api_specs:
- filename: alethialabs-io-access-api-openapi.yml
  format: yaml
  label: Alethia Access API
  slug: alethialabs-io-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alethialabs-io/openapi/alethialabs-io-access-api-openapi.yml
- filename: alethialabs-io-account-api-openapi.yml
  format: yaml
  label: Alethia Account API
  slug: alethialabs-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alethialabs-io/openapi/alethialabs-io-account-api-openapi.yml
- filename: alethialabs-io-alerts-api-openapi.yml
  format: yaml
  label: Alethia Alerts API
  slug: alethialabs-io-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alethialabs-io/openapi/alethialabs-io-alerts-api-openapi.yml
- filename: alethialabs-io-catalog-api-openapi.yml
  format: yaml
  label: Alethia Catalog API
  slug: alethialabs-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alethialabs-io/openapi/alethialabs-io-catalog-api-openapi.yml
- filename: alethialabs-io-classification-api-openapi.yml
  format: yaml
  label: Alethia Classification API
  slug: alethialabs-io-classification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alethialabs-io/openapi/alethialabs-io-classification-api-openapi.yml
- filename: alethialabs-io-cloud-accounts-api-openapi.yml
  format: yaml
  label: Alethia Cloud accounts API
  slug: alethialabs-io-cloud-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alethialabs-io/openapi/alethialabs-io-cloud-accounts-api-openapi.yml
- filename: alethialabs-io-clusters-api-openapi.yml
  format: yaml
  label: Alethia Clusters API
  slug: alethialabs-io-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alethialabs-io/openapi/alethialabs-io-clusters-api-openapi.yml
- filename: alethialabs-io-configurations-api-openapi.yml
  format: yaml
  label: Alethia Configurations API
  slug: alethialabs-io-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alethialabs-io/openapi/alethialabs-io-configurations-api-openapi.yml
- filename: alethialabs-io-jobs-api-openapi.yml
  format: yaml
  label: Alethia Jobs API
  slug: alethialabs-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alethialabs-io/openapi/alethialabs-io-jobs-api-openapi.yml
- filename: alethialabs-io-projects-api-openapi.yml
  format: yaml
  label: Alethia Projects API
  slug: alethialabs-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alethialabs-io/openapi/alethialabs-io-projects-api-openapi.yml
- filename: alethialabs-io-repositories-api-openapi.yml
  format: yaml
  label: Alethia Repositories API
  slug: alethialabs-io-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alethialabs-io/openapi/alethialabs-io-repositories-api-openapi.yml
- filename: alethialabs-io-runners-api-openapi.yml
  format: yaml
  label: Alethia Runners API
  slug: alethialabs-io-runners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alethialabs-io/openapi/alethialabs-io-runners-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Alethia Authentication
name_suffix: Authentication
oauth_flows: []
overview: Alethia secures its APIs with http across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Alethia
provider_slug: alethialabs-io
scheme_count: 4
schemes:
- description: A device-login token from `alethia login`, or a service token (`alethia_sat_…`).
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/alethialabs-io-openapi.yml
  type: http
- authorization_endpoint: https://alethialabs.io/api/auth/oauth2/authorize
  authorization_server: https://alethialabs.io/api/auth
  description: 'OAuth 2.1 for the MCP server: authorization code + PKCE, dynamic client registration and client ID metadata documents, DPoP supported.'
  grant_types:
  - authorization_code
  - client_credentials
  - refresh_token
  name: mcp-oauth
  registration_endpoint: https://alethialabs.io/api/auth/oauth2/register
  sources:
  - https://alethialabs.io/api/auth/.well-known/oauth-authorization-server
  token_endpoint: https://alethialabs.io/api/auth/oauth2/token
  type: oauth2
- description: SCIM 2.0 endpoint accepts a bearer credential or OAuth client credentials.
  name: scim-bearer
  scheme: bearer
  sources:
  - https://alethialabs.io/docs/reference/api/identity/scim
  type: http
- description: 'Runner APIs: X-Runner-ID + X-Runner-Token (SHA-256 hashed token).'
  in: header
  name: runner-token
  sources:
  - https://alethialabs.io/docs/reference/api.md
  type: apiKey
slug: alethialabs-io-authentication
source_filename: alethialabs-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://alethialabs.io/docs/concepts/authentication\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: A device-login token from `alethia login`, or a service token (`alethia_sat_…`).\n  sources:\n  - openapi/alethialabs-io-openapi.yml\n- name: mcp-oauth\n  type: oauth2\n  description: 'OAuth 2.1 for the MCP server: authorization code + PKCE, dynamic client registration and client ID metadata documents, DPoP supported.'\n  authorization_server: https://alethialabs.io/api/auth\n  authorization_endpoint: https://alethialabs.io/api/auth/oauth2/authorize\n  token_endpoint: https://alethialabs.io/api/auth/oauth2/token\n  registration_endpoint: https://alethialabs.io/api/auth/oauth2/register\n  grant_types:\n  - authorization_code\n  - client_credentials\n  - refresh_token\n  sources:\n  - https://alethialabs.io/api/auth/.well-known/oauth-authorization-server\n- name: scim-bearer\n\
  \  type: http\n  scheme: bearer\n  description: SCIM 2.0 endpoint accepts a bearer credential or OAuth client credentials.\n  sources:\n  - https://alethialabs.io/docs/reference/api/identity/scim\n- name: runner-token\n  type: apiKey\n  in: header\n  description: 'Runner APIs: X-Runner-ID + X-Runner-Token (SHA-256 hashed token).'\n  sources:\n  - https://alethialabs.io/docs/reference/api.md\ndocs: https://alethialabs.io/docs/reference/cli/authentication\n"
source_yaml_url: https://artifacts.apis.io/alethialabs-io/authentication/alethialabs-io-authentication.yml
summary_line: http · 4 schemes
tags:
- Company
- Kubernetes
- Infrastructure as Code
- Multi-Cloud
- Cloud Infrastructure
- DevOps
- MCP
- Platform Engineering
- Open Source
- GitOps
---
