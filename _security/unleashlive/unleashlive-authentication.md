---
anonymous_access: false
api_key_in: []
api_specs:
- filename: unleashlive-analytics-api-openapi.yml
  format: yaml
  label: Unleash Live Analytics API
  slug: unleashlive-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unleashlive/openapi/unleashlive-analytics-api-openapi.yml
- filename: unleashlive-annotations-api-openapi.yml
  format: yaml
  label: Unleash Live Annotations API
  slug: unleashlive-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unleashlive/openapi/unleashlive-annotations-api-openapi.yml
- filename: unleashlive-flight-logs-api-openapi.yml
  format: yaml
  label: Unleash Live Flight Logs API
  slug: unleashlive-flight-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unleashlive/openapi/unleashlive-flight-logs-api-openapi.yml
- filename: unleashlive-jobs-api-openapi.yml
  format: yaml
  label: Unleash Live Jobs API
  slug: unleashlive-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unleashlive/openapi/unleashlive-jobs-api-openapi.yml
- filename: unleashlive-missions-api-openapi.yml
  format: yaml
  label: Unleash Live Missions API
  slug: unleashlive-missions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unleashlive/openapi/unleashlive-missions-api-openapi.yml
- filename: unleashlive-tasks-api-openapi.yml
  format: yaml
  label: Unleash Live Tasks API
  slug: unleashlive-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unleashlive/openapi/unleashlive-tasks-api-openapi.yml
- filename: unleashlive-live-streams-api-openapi.yml
  format: yaml
  label: Unleash Live Live Streams API
  slug: unleashlive-live-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unleashlive/openapi/unleashlive-live-streams-api-openapi.yml
auth_types: []
description: Authentication methods published on Unleash Live API documentation.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Unleash Live Authentication
name_suffix: Authentication
oauth_flows: []
overview: Unleash Live declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Unleash Live
provider_slug: unleashlive
scheme_count: 3
schemes:
- default_expiry: 30 days
  evidence: All API requests use Bearer token authentication.
  expiry_options:
  - 7 days
  - 30 days
  - 60 days
  - 90 days
  - 1 year
  header: Authorization
  how_to_obtain: Create a PAT via the UI (Your Profile → Developers → Create Token) and copy the token value shown once.
  location: header
  name: Personal Access Token (PAT)
  note: PATs inherit the permissions of the role assigned when the token is created. Personal Access Tokens are the recommended authentication method.
  prerequisite: Developer mode is enabled on your profile
  revocation: Revoke a token any time via Your Profile → Developers
  roles:
  - Viewer (read-only access)
  - Contributor (create and update access)
  - Admin (full administrative access)
  token_prefix: ul_pat_
  type: http-bearer
- evidence: Every GraphQL request must include the header authorization with the ID token. Every REST request must include the header X-Amz-Cognito-Security-Token with the security token.
  header: Authorization / X-Amz-Cognito-Security-Token
  how_to_obtain: Use the Cognito helpers or the AWS CLI command shown to initiate auth and receive access, ID, and refresh tokens.
  location: header
  name: Legacy Cognito JWT
  note: Every REST request must include the header X-Amz-Cognito-Security-Token; GraphQL requests use the authorization header with the ID token. Region ap-southeast-2.
  status: legacy
  type: jwt
- evidence: API key authentication is still available today, but it is a legacy authentication method and will be deprecated in a future release.
  how_to_obtain: Contact Unleash live or your Account Manager (support@unleashlive.com).
  name: Legacy API Key
  note: This authentication method is mainly used to fetch analytics data generated during your AI sessions.
  status: planned deprecation
  type: apiKey
slug: unleashlive-authentication
source_filename: unleashlive-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.unleashlive.com/api-documentation/authentication/
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.unleashlive.com/api-documentation/authentication/\nsources:\n- https://developer.unleashlive.com/api-documentation/authentication/\n- https://docs.unleashlive.com/api-documentation/authentication/\ndescription: Authentication methods published on Unleash Live API documentation.\nschemes:\n- type: http-bearer\n  name: Personal Access Token (PAT)\n  evidence: All API requests use Bearer token authentication.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a PAT via the UI (Your Profile → Developers → Create Token)\n    and copy the token value shown once.\n  token_prefix: ul_pat_\n  roles:\n  - Viewer (read-only access)\n  - Contributor (create and update access)\n  - Admin (full administrative access)\n  expiry_options:\n  - 7 days\n  - 30 days\n  - 60 days\n  - 90 days\n  - 1 year\n  default_expiry: 30 days\n  revocation: Revoke a token any\
  \ time via Your Profile → Developers\n  prerequisite: Developer mode is enabled on your profile\n  note: PATs inherit the permissions of the role assigned when the token is created.\n    Personal Access Tokens are the recommended authentication method.\n- type: jwt\n  name: Legacy Cognito JWT\n  evidence: Every GraphQL request must include the header authorization with the ID\n    token. Every REST request must include the header X-Amz-Cognito-Security-Token\n    with the security token.\n  location: header\n  header: Authorization / X-Amz-Cognito-Security-Token\n  how_to_obtain: Use the Cognito helpers or the AWS CLI command shown to initiate\n    auth and receive access, ID, and refresh tokens.\n  status: legacy\n  note: Every REST request must include the header X-Amz-Cognito-Security-Token; GraphQL\n    requests use the authorization header with the ID token. Region ap-southeast-2.\n- type: apiKey\n  name: Legacy API Key\n  status: planned deprecation\n  evidence: API key authentication\
  \ is still available today, but it is a legacy authentication\n    method and will be deprecated in a future release.\n  how_to_obtain: Contact Unleash live or your Account Manager (support@unleashlive.com).\n  note: This authentication method is mainly used to fetch analytics data generated\n    during your AI sessions.\ndocs: https://developer.unleashlive.com/api-documentation/authentication/\nbase_url: https://api.unleashlive.com\nopenapi_scheme:\n  bearerAuth:\n    type: http\n    scheme: bearer\n    bearerFormat: JWT\noauth2: false\n"
source_yaml_url: https://artifacts.apis.io/unleashlive/authentication/unleashlive-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Computer Vision
- Artificial Intelligence
- Drones
- Video Analytics
- Infrastructure Inspection
- Energy
- Mining
---
