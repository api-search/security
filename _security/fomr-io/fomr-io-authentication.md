---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fomr-io-domains-api-openapi.yml
  format: yaml
  label: Fomr Domains API
  slug: fomr-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fomr-io/openapi/fomr-io-domains-api-openapi.yml
- filename: fomr-io-forms-api-openapi.yml
  format: yaml
  label: Fomr Forms API
  slug: fomr-io-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fomr-io/openapi/fomr-io-forms-api-openapi.yml
- filename: fomr-io-identity-api-openapi.yml
  format: yaml
  label: Fomr Identity API
  slug: fomr-io-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fomr-io/openapi/fomr-io-identity-api-openapi.yml
- filename: fomr-io-submissions-api-openapi.yml
  format: yaml
  label: Fomr Submissions API
  slug: fomr-io-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fomr-io/openapi/fomr-io-submissions-api-openapi.yml
- filename: fomr-io-templates-api-openapi.yml
  format: yaml
  label: Fomr Templates API
  slug: fomr-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fomr-io/openapi/fomr-io-templates-api-openapi.yml
- filename: fomr-io-themes-api-openapi.yml
  format: yaml
  label: Fomr Themes API
  slug: fomr-io-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fomr-io/openapi/fomr-io-themes-api-openapi.yml
- filename: fomr-io-usage-api-openapi.yml
  format: yaml
  label: Fomr Usage API
  slug: fomr-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fomr-io/openapi/fomr-io-usage-api-openapi.yml
- filename: fomr-io-workflows-api-openapi.yml
  format: yaml
  label: Fomr Workflows API
  slug: fomr-io-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fomr-io/openapi/fomr-io-workflows-api-openapi.yml
- filename: fomr-io-workspaces-api-openapi.yml
  format: yaml
  label: Fomr Workspaces API
  slug: fomr-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fomr-io/openapi/fomr-io-workspaces-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Fomr Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fomr secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Fomr
provider_slug: fomr-io
scheme_count: 2
schemes:
- bearerFormat: Personal Access Token
  description: Every Platform API request is authenticated with a Personal Access Token sent in an Authorization header. The API accepts no cookies, no query-string tokens, and no credentials in the request body.
  failure_codes:
  - UNAUTHORIZED
  - PERSONAL_ACCESS_TOKEN_EXPIRED
  - PERSONAL_ACCESS_TOKEN_REVOKED
  - PERSONAL_ACCESS_TOKEN_NOT_PERMITTED
  header: 'Authorization: Bearer $FOMR_TOKEN'
  identity_operation: getMe
  name: bearerAuth
  permission_model: Token acts as one member of one organization and carries that member's role permissions at the moment of each call; creating/using tokens requires the Personal Access Token permission (Admin role).
  scheme: bearer
  sources:
  - openapi/fomr-io-openapi.yml
  - https://fomr.io/help/api/authentication
  token_format: fomrt_ followed by 43 letters and digits
  token_lifecycle:
    default_expiry: 90 days
    max_active_per_member: 10
    max_expiry: 365 days (minimum one hour); "No expiration" also selectable
    rotation: Rotate in Settings > API, or create a replacement and revoke the old token for zero-downtime rotation
    self_revoke_operation: revokeCurrentToken
    shown_once: true
  type: http
- applies_to: https://platform.fomr.io/mcp
  description: MCP clients connect over Streamable HTTP with OAuth and the member's consent; grants are managed under Settings > MCP. GET /v1/me reports credential.kind hosted_mcp_grant for such calls.
  name: hostedMcpOAuth
  sources:
  - https://fomr.io/help/api/changelog
  - https://fomr.io/help/api/authentication
  type: oauth2
slug: fomr-io-authentication
source_filename: fomr-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://fomr.io/help/api/authentication\ndocs: https://fomr.io/help/api/authentication\nsummary:\n  types:\n  - http\n  note: Platform API accepts only Personal Access Tokens as Bearer credentials. The hosted MCP server (https://platform.fomr.io/mcp) uses OAuth with member consent (Hosted MCP Grants), per the API changelog 2026-11-18 entry.\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: Personal Access Token\n  token_format: fomrt_ followed by 43 letters and digits\n  header: 'Authorization: Bearer $FOMR_TOKEN'\n  description: Every Platform API request is authenticated with a Personal Access Token sent in an Authorization header. The API accepts no cookies, no query-string tokens, and no credentials in the request body.\n  token_lifecycle:\n    default_expiry: 90 days\n    max_expiry: 365 days (minimum one hour); \"No expiration\" also selectable\n    max_active_per_member: 10\n    shown_once:\
  \ true\n    rotation: Rotate in Settings > API, or create a replacement and revoke the old token for zero-downtime rotation\n    self_revoke_operation: revokeCurrentToken\n  identity_operation: getMe\n  permission_model: Token acts as one member of one organization and carries that member's role permissions at the moment of each call; creating/using tokens requires the Personal Access Token permission (Admin role).\n  failure_codes:\n  - UNAUTHORIZED\n  - PERSONAL_ACCESS_TOKEN_EXPIRED\n  - PERSONAL_ACCESS_TOKEN_REVOKED\n  - PERSONAL_ACCESS_TOKEN_NOT_PERMITTED\n  sources:\n  - openapi/fomr-io-openapi.yml\n  - https://fomr.io/help/api/authentication\n- name: hostedMcpOAuth\n  type: oauth2\n  applies_to: https://platform.fomr.io/mcp\n  description: MCP clients connect over Streamable HTTP with OAuth and the member's consent; grants are managed under Settings > MCP. GET /v1/me reports credential.kind hosted_mcp_grant for such calls.\n  sources:\n  - https://fomr.io/help/api/changelog\n  -\
  \ https://fomr.io/help/api/authentication\n"
source_yaml_url: https://artifacts.apis.io/fomr-io/authentication/fomr-io-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- Forms
- Form Builder
- MCP
- AI Agents
- Surveys
- No Code
---
