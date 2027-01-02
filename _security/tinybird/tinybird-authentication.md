---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tinybird-analyze-api-openapi.yml
  format: yaml
  label: Tinybird Analyze API
  slug: tinybird-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinybird/openapi/tinybird-analyze-api-openapi.yml
- filename: tinybird-data-sources-api-openapi.yml
  format: yaml
  label: Tinybird Data Sources API
  slug: tinybird-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinybird/openapi/tinybird-data-sources-api-openapi.yml
- filename: tinybird-environment-variables-api-openapi.yml
  format: yaml
  label: Tinybird Environment Variables API
  slug: tinybird-environment-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinybird/openapi/tinybird-environment-variables-api-openapi.yml
- filename: tinybird-events-api-openapi.yml
  format: yaml
  label: Tinybird Events API
  slug: tinybird-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinybird/openapi/tinybird-events-api-openapi.yml
- filename: tinybird-jobs-api-openapi.yml
  format: yaml
  label: Tinybird Jobs API
  slug: tinybird-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinybird/openapi/tinybird-jobs-api-openapi.yml
- filename: tinybird-organizations-api-openapi.yml
  format: yaml
  label: Tinybird Organizations API
  slug: tinybird-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinybird/openapi/tinybird-organizations-api-openapi.yml
- filename: tinybird-pipes-api-openapi.yml
  format: yaml
  label: Tinybird Pipes API
  slug: tinybird-pipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinybird/openapi/tinybird-pipes-api-openapi.yml
- filename: tinybird-query-api-openapi.yml
  format: yaml
  label: Tinybird Query API
  slug: tinybird-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinybird/openapi/tinybird-query-api-openapi.yml
- filename: tinybird-sink-pipes-api-openapi.yml
  format: yaml
  label: Tinybird Sink Pipes API
  slug: tinybird-sink-pipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinybird/openapi/tinybird-sink-pipes-api-openapi.yml
- filename: tinybird-tokens-api-openapi.yml
  format: yaml
  label: Tinybird Tokens API
  slug: tinybird-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinybird/openapi/tinybird-tokens-api-openapi.yml
auth_types:
- http
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Tinybird Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tinybird secures its APIs with http and apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Tinybird
provider_slug: tinybird
scheme_count: 2
schemes:
- description: 'You can send a Bearer authorization header to authenticate API calls. With cURL, use -H "Authorization: Bearer <token>".'
  in: header
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/_original/tinybird-openapi.yml
  - https://www.tinybird.co/docs/api-reference
  type: http
- description: You can also specify the Token using a parameter in the URL, using token=<token>.
  in: query
  name: tokenQueryParam
  note: Documented in the API overview; not declared as a securityScheme in the OpenAPI.
  parameter: token
  sources:
  - https://www.tinybird.co/docs/api-reference
  type: apiKey
slug: tinybird-authentication
source_filename: tinybird-authentication.yml
source_heading: Authentication Profile
source_url: https://www.tinybird.co/docs/api-reference
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.tinybird.co/docs/api-reference\nsources:\n- https://www.tinybird.co/docs/api-reference\n- https://www.tinybird.co/docs/forward/core-concepts/tokens\n- https://www.tinybird.co/docs/forward/core-concepts/static-tokens\n- https://tinybird.co/docs/forward/core-concepts/jwt\n- https://www.tinybird.co/docs/api-reference/token-api\n- openapi/_original/tinybird-openapi.yml\ndocs: https://www.tinybird.co/docs/forward/core-concepts/tokens\nsummary:\n  types:\n  - http\n  - apiKey\n  oauth2: false\n  note: Tinybird uses its own tokens for every API call (\"Tinybird uses Tokens for every API call.\"). No OAuth 2.0 / OIDC flow is documented\n    for the REST API.\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  in: header\n  description: 'You can send a Bearer authorization header to authenticate API calls. With cURL, use -H \"Authorization: Bearer <token>\".'\n  sources:\n  - openapi/_original/tinybird-openapi.yml\n\
  \  - https://www.tinybird.co/docs/api-reference\n- name: tokenQueryParam\n  type: apiKey\n  in: query\n  parameter: token\n  description: You can also specify the Token using a parameter in the URL, using token=<token>.\n  sources:\n  - https://www.tinybird.co/docs/api-reference\n  note: Documented in the API overview; not declared as a securityScheme in the OpenAPI.\ntoken_types:\n- name: Static Tokens\n  description: Use them to perform operations on your account, like importing data, creating Data Sources, or publishing APIs using the CLI or REST\n    API. Use them to read data as well, and be mindful of their permanent nature.\n  defaults:\n  - Workspace admin token\n  - Admin <your-email> token (CLI token, stored in .tinyb by tb login)\n  - User token (required only for certain operations, like creating Workspaces)\n  management: Tokens API (listTokens, createToken, getToken, updateToken, deleteToken, refreshToken)\n- name: JSON Web Tokens\n  description: Use them to read from published\
  \ API Endpoints that expose your data to an app when you want to implement filtering per user through\n    fixed parameters (RBAC) or apply rate limiting for different end users of Tinybird Endpoints.\n  algorithm: HS256\n  algorithm_text: Tinybird always uses HS256 as the algorithm for JWTs and doesn't read the alg field in the JWT header.\n  signing_key: Workspace admin token\n  expiry: Setting the exp field in the JWT payload is mandatory, and not setting it results in a 403 HTTP status code from Tinybird when requesting\n    the API endpoint.\n  revocation: You can't refresh JWTs individually from inside Tinybird because Tinybird doesn't store them. Refresh them from your app, or globally\n    invalidate all JWTs by refreshing your Admin Token.\nscopes:\n  docs: https://www.tinybird.co/docs/forward/core-concepts/static-tokens\n  note: Tinybird token scopes (not OAuth scopes).\n  resource_scoped:\n  - scope: DATASOURCES:READ:datasource_name\n    description: Grants the token read permissions\
  \ on the specified data sources\n  - scope: DATASOURCES:APPEND:datasource_name\n    description: Grants the token permission to append data to the specified data source.\n  - scope: PIPES:READ:pipe_name\n    description: Grants the token read permissions for the specified pipe.\n  workspace_and_org:\n  - WORKSPACE:READ_ALL\n  - WORKSPACE:DEPLOY\n  - ADMIN\n  - TOKENS\n  - ORG_DATASOURCES:READ\nenvironment:\n  env_vars:\n  - TINYBIRD_TOKEN\n  - TINYBIRD_URL\n  - TB_TOKEN\n  - TB_HOST\n  note: SDK CLIs read TINYBIRD_TOKEN and TINYBIRD_URL from .env.local; the tb CLI --token defaults to TB_TOKEN, then the .tinyb file.\ntransport: You must make all API requests over HTTPS.\n"
source_yaml_url: https://artifacts.apis.io/tinybird/authentication/tinybird-authentication.yml
summary_line: http/apiKey · 2 schemes
tags:
- Analytics
- Data
- Real-Time
- SQL
- Streaming
- ClickHouse
- Database
- Ingestion
---
