---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: openlegaldata-io-annotation-labels-api-openapi.yml
  format: yaml
  label: Open Legal Data Annotation Labels API
  slug: openlegaldata-io-annotation-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-annotation-labels-api-openapi.yml
- filename: openlegaldata-io-case-annotations-api-openapi.yml
  format: yaml
  label: Open Legal Data Case Annotations API
  slug: openlegaldata-io-case-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-case-annotations-api-openapi.yml
- filename: openlegaldata-io-case-markers-api-openapi.yml
  format: yaml
  label: Open Legal Data Case Markers API
  slug: openlegaldata-io-case-markers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-case-markers-api-openapi.yml
- filename: openlegaldata-io-cases-api-openapi.yml
  format: yaml
  label: Open Legal Data Cases API
  slug: openlegaldata-io-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-cases-api-openapi.yml
- filename: openlegaldata-io-citations-api-openapi.yml
  format: yaml
  label: Open Legal Data Citations API
  slug: openlegaldata-io-citations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-citations-api-openapi.yml
- filename: openlegaldata-io-cities-api-openapi.yml
  format: yaml
  label: Open Legal Data Cities API
  slug: openlegaldata-io-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-cities-api-openapi.yml
- filename: openlegaldata-io-countries-api-openapi.yml
  format: yaml
  label: Open Legal Data Countries API
  slug: openlegaldata-io-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-countries-api-openapi.yml
- filename: openlegaldata-io-courts-api-openapi.yml
  format: yaml
  label: Open Legal Data Courts API
  slug: openlegaldata-io-courts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-courts-api-openapi.yml
- filename: openlegaldata-io-law-books-api-openapi.yml
  format: yaml
  label: Open Legal Data Law Books API
  slug: openlegaldata-io-law-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-law-books-api-openapi.yml
- filename: openlegaldata-io-laws-api-openapi.yml
  format: yaml
  label: Open Legal Data Laws API
  slug: openlegaldata-io-laws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-laws-api-openapi.yml
- filename: openlegaldata-io-mcp-api-openapi.yml
  format: yaml
  label: Open Legal Data MCP API
  slug: openlegaldata-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-mcp-api-openapi.yml
- filename: openlegaldata-io-me-api-openapi.yml
  format: yaml
  label: Open Legal Data Me API
  slug: openlegaldata-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-me-api-openapi.yml
- filename: openlegaldata-io-oauth-api-openapi.yml
  format: yaml
  label: Open Legal Data OAuth API
  slug: openlegaldata-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-oauth-api-openapi.yml
- filename: openlegaldata-io-references-api-openapi.yml
  format: yaml
  label: Open Legal Data References API
  slug: openlegaldata-io-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-references-api-openapi.yml
- filename: openlegaldata-io-states-api-openapi.yml
  format: yaml
  label: Open Legal Data States API
  slug: openlegaldata-io-states-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-states-api-openapi.yml
- filename: openlegaldata-io-token-auth-api-openapi.yml
  format: yaml
  label: Open Legal Data Token Auth API
  slug: openlegaldata-io-token-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-token-auth-api-openapi.yml
- filename: openlegaldata-io-users-api-openapi.yml
  format: yaml
  label: Open Legal Data Users API
  slug: openlegaldata-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-users-api-openapi.yml
- filename: openlegaldata-io-whoami-api-openapi.yml
  format: yaml
  label: Open Legal Data Whoami API
  slug: openlegaldata-io-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegaldata-io/openapi/openlegaldata-io-whoami-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Open Legal Data Authentication
name_suffix: Authentication
oauth_flows: []
overview: Open Legal Data secures its APIs with apiKey and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Open Legal Data
provider_slug: openlegaldata-io
scheme_count: 3
schemes:
- description: 'API token created under Konto -> API (https://de.openlegaldata.io/accounts/api/) after registering and confirming an e-mail address; shown only once. Sent as "Authorization: Token $OLDP_API_TOKEN". New tokens are read-only; write access is granted on request.'
  format: Token <token>
  in: header
  name: api_key
  parameter: Authorization
  sources:
  - openapi/openlegaldata-io-openapi.yml
  - https://de.openlegaldata.io/pages/api/
  type: apiKey
- description: Django session authentication for the browsable API (documented as option 2 in the developer docs).
  name: session
  sources:
  - https://openlegaldata.github.io/oldp/main/api/api-overview.html
  type: session
- applies_to: https://de.openlegaldata.io/mcp
  description: Optional OAuth 2.0 sign-in for the MCP server; anonymous MCP use is allowed on a shared budget. submit_feedback requires sign-in.
  dynamic_client_registration: https://de.openlegaldata.io/oauth/register/
  flows:
    authorizationCode:
      authorizationUrl: https://de.openlegaldata.io/oauth/authorize/
      scopes:
        read: Read access
      tokenUrl: https://de.openlegaldata.io/oauth/token/
  metadata:
  - https://de.openlegaldata.io/.well-known/oauth-authorization-server
  - https://de.openlegaldata.io/.well-known/oauth-protected-resource
  name: mcp_oauth
  pkce: S256
  sources:
  - https://de.openlegaldata.io/.well-known/oauth-authorization-server
  - https://openlegaldata.github.io/oldp/main/mcp.html
  type: oauth2
slug: openlegaldata-io-authentication
source_filename: openlegaldata-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://de.openlegaldata.io/pages/api/\ndocs: https://de.openlegaldata.io/pages/api/\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\n  anonymous_access: true\nschemes:\n- name: api_key\n  type: apiKey\n  in: header\n  parameter: Authorization\n  format: Token <token>\n  description: 'API token created under Konto -> API (https://de.openlegaldata.io/accounts/api/) after registering and confirming an e-mail address; shown only once. Sent as \"Authorization: Token $OLDP_API_TOKEN\". New tokens are read-only; write access is granted on request.'\n  sources:\n  - openapi/openlegaldata-io-openapi.yml\n  - https://de.openlegaldata.io/pages/api/\n- name: session\n  type: session\n  description: Django session authentication for the browsable API (documented as option 2 in the developer docs).\n  sources:\n  - https://openlegaldata.github.io/oldp/main/api/api-overview.html\n- name: mcp_oauth\n  type: oauth2\n\
  \  applies_to: https://de.openlegaldata.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://de.openlegaldata.io/oauth/authorize/\n      tokenUrl: https://de.openlegaldata.io/oauth/token/\n      scopes:\n        read: Read access\n  pkce: S256\n  dynamic_client_registration: https://de.openlegaldata.io/oauth/register/\n  metadata:\n  - https://de.openlegaldata.io/.well-known/oauth-authorization-server\n  - https://de.openlegaldata.io/.well-known/oauth-protected-resource\n  description: Optional OAuth 2.0 sign-in for the MCP server; anonymous MCP use is allowed on a shared budget. submit_feedback requires sign-in.\n  sources:\n  - https://de.openlegaldata.io/.well-known/oauth-authorization-server\n  - https://openlegaldata.github.io/oldp/main/mcp.html\nanonymous:\n  allowed: true\n  note: Without sign-in the REST API allows 100 requests per day; citation/reference endpoints (references/, citing_cases/, citing_laws/, /api/references/) answer 401 without a token.\ndocs_all:\n\
  - https://de.openlegaldata.io/pages/api/\n- https://openlegaldata.github.io/oldp/main/api/api-overview.html\n- https://openlegaldata.github.io/oldp/main/mcp.html\n"
source_yaml_url: https://artifacts.apis.io/openlegaldata-io/authentication/openlegaldata-io-authentication.yml
summary_line: apiKey/oauth2 · 3 schemes
tags:
- Company
- Legal
- Open Data
- Court Decisions
- Legislation
- Germany
- Case Law
- MCP
- Citations
---
