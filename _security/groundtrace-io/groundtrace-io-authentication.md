---
anonymous_access: false
api_key_in: []
api_specs:
- filename: groundtrace-io-companies-api-openapi.yml
  format: yaml
  label: Groundtrace Companies API
  slug: groundtrace-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-companies-api-openapi.yml
- filename: groundtrace-io-coverage-api-openapi.yml
  format: yaml
  label: Groundtrace Coverage API
  slug: groundtrace-io-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-coverage-api-openapi.yml
- filename: groundtrace-io-evidence-api-openapi.yml
  format: yaml
  label: Groundtrace Evidence API
  slug: groundtrace-io-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-evidence-api-openapi.yml
- filename: groundtrace-io-keys-api-openapi.yml
  format: yaml
  label: Groundtrace Keys API
  slug: groundtrace-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-keys-api-openapi.yml
- filename: groundtrace-io-ops-api-openapi.yml
  format: yaml
  label: Groundtrace Ops API
  slug: groundtrace-io-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-ops-api-openapi.yml
- filename: groundtrace-io-projects-api-openapi.yml
  format: yaml
  label: Groundtrace Projects API
  slug: groundtrace-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-projects-api-openapi.yml
- filename: groundtrace-io-public-api-openapi.yml
  format: yaml
  label: Groundtrace Public API
  slug: groundtrace-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-public-api-openapi.yml
- filename: groundtrace-io-usage-api-openapi.yml
  format: yaml
  label: Groundtrace Usage API
  slug: groundtrace-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-usage-api-openapi.yml
- filename: groundtrace-io-watch-api-openapi.yml
  format: yaml
  label: Groundtrace Watch API
  slug: groundtrace-io-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-watch-api-openapi.yml
- filename: groundtrace-io-website-api-openapi.yml
  format: yaml
  label: Groundtrace Website API
  slug: groundtrace-io-website-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundtrace-io/openapi/groundtrace-io-website-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Groundtrace Authentication
name_suffix: Authentication
oauth_flows: []
overview: Groundtrace declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Groundtrace
provider_slug: groundtrace-io
scheme_count: 2
schemes:
- applies_to:
  - REST API
  - MCP server
  format: 'Authorization: Bearer <key>'
  header: Authorization
  in: header
  name: apiKey
  note: Create keys in the web app under API & MCP; up to five at a time; revoking a key stops it within a minute.
  scheme: bearer
  type: http
- applies_to:
  - MCP server
  authorization_server: https://clerk.groundtrace.io
  flows:
  - authorizationCode
  name: oauth
  note: Assistant opens Groundtrace sign-in; client registers itself or sends a client ID metadata document. Authorization server metadata at https://api.groundtrace.io/.well-known/oauth-authorization-server.
  protected_resource_metadata: https://api.groundtrace.io/.well-known/oauth-protected-resource
  scopes:
  - profile
  - email
  type: oauth2
slug: groundtrace-io-authentication
source_filename: groundtrace-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://groundtrace.io/connect\ndocs: https://groundtrace.io/connect\nname: Groundtrace authentication\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer <key>'\n  applies_to:\n  - REST API\n  - MCP server\n  note: Create keys in the web app under API & MCP; up to five at a time; revoking a key stops it within a minute.\n- name: oauth\n  type: oauth2\n  applies_to:\n  - MCP server\n  authorization_server: https://clerk.groundtrace.io\n  protected_resource_metadata: https://api.groundtrace.io/.well-known/oauth-protected-resource\n  scopes:\n  - profile\n  - email\n  flows:\n  - authorizationCode\n  note: Assistant opens Groundtrace sign-in; client registers itself or sends a client ID metadata document. Authorization server metadata at https://api.groundtrace.io/.well-known/oauth-authorization-server.\nspec_declares: none - the OpenAPI document has\
  \ no securitySchemes; the schemes above come from the provider docs and its served OAuth discovery documents\n"
source_yaml_url: https://artifacts.apis.io/groundtrace-io/authentication/groundtrace-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Construction
- Construction Leads
- Energy
- Data Center
- Infrastructure
- Public Records
- MCP
---
