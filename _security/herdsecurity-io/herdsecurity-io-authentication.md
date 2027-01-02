---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: herdsecurity-io-audit-logs-api-openapi.yml
  format: yaml
  label: Herd Security Audit Logs API
  slug: herdsecurity-io-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-audit-logs-api-openapi.yml
- filename: herdsecurity-io-enrollments-api-openapi.yml
  format: yaml
  label: Herd Security Enrollments API
  slug: herdsecurity-io-enrollments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-enrollments-api-openapi.yml
- filename: herdsecurity-io-groups-api-openapi.yml
  format: yaml
  label: Herd Security Groups API
  slug: herdsecurity-io-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-groups-api-openapi.yml
- filename: herdsecurity-io-integration-evidence-api-openapi.yml
  format: yaml
  label: Herd Security Integration / Evidence API
  slug: herdsecurity-io-integration-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-integration-evidence-api-openapi.yml
- filename: herdsecurity-io-phishing-api-openapi.yml
  format: yaml
  label: Herd Security Phishing API
  slug: herdsecurity-io-phishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-phishing-api-openapi.yml
- filename: herdsecurity-io-points-api-openapi.yml
  format: yaml
  label: Herd Security Points API
  slug: herdsecurity-io-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-points-api-openapi.yml
- filename: herdsecurity-io-tags-api-openapi.yml
  format: yaml
  label: Herd Security Tags API
  slug: herdsecurity-io-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-tags-api-openapi.yml
- filename: herdsecurity-io-tracks-api-openapi.yml
  format: yaml
  label: Herd Security Tracks API
  slug: herdsecurity-io-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-tracks-api-openapi.yml
- filename: herdsecurity-io-trainings-api-openapi.yml
  format: yaml
  label: Herd Security Trainings API
  slug: herdsecurity-io-trainings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-trainings-api-openapi.yml
- filename: herdsecurity-io-users-api-openapi.yml
  format: yaml
  label: Herd Security Users API
  slug: herdsecurity-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-users-api-openapi.yml
auth_types:
- apiKey
- oauth2
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Herd Security Authentication
name_suffix: Authentication
oauth_flows: []
overview: Herd Security secures its APIs with apiKey, oauth2, and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Herd Security
provider_slug: herdsecurity-io
scheme_count: 3
schemes:
- description: 'API key for authentication, sent in the `X-API-Key` header. Create keys in the Herd Security dashboard under Settings > API Keys.


    **Scopes.** A key holds one or more read scopes, and every operation names the one scope it requires. A key without that scope gets a 403 (`ForbiddenError`). The scopes, with the permissions behind each:


    - `content.read`: needs `training.view` + `track.view`

    - `users.'
  expiry: 30, 90 or 365 days, or never
  failure:
    '401': missing, malformed, inactive, expired or deleted key
    '403': API key lacks the required scope
  in: header
  key_format: herd_<keyId>_<secret>
  key_prefix: herd_
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/herdsecurity-io-openapi.yml
  surface: REST /api/v1
  type: apiKey
- authorization_server: https://api.herdsecurity.io
  docs: https://herd-security.gitbook.io/herd-security-docs/api-documentation/mcp-server
  dynamic_client_registration: true
  flows:
  - authorizationCode
  name: HerdMCPOAuth
  note: 'MCP tokens are separate from API keys: they do not authenticate against /api/v1, and an API key does not authenticate against /mcp.'
  pkce: true
  protected_resource_metadata: https://api.herdsecurity.io/.well-known/oauth-protected-resource
  surface: MCP https://api.herdsecurity.io/mcp
  type: oauth2
- docs: https://herd-security.gitbook.io/herd-security-docs/setup-and-integrations/settings/scim-provisioning
  name: SCIMToken
  note: self-serve SCIM tokens created in Settings
  scheme: bearer
  surface: SCIM https://api.herdsecurity.io/scim/v2
  type: http
slug: herdsecurity-io-authentication
source_filename: herdsecurity-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://herd-security.gitbook.io/herd-security-docs/api-documentation/authentication\n- https://herd-security.gitbook.io/herd-security-docs/api-documentation/mcp-server\n- openapi/herdsecurity-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: 'API key for authentication, sent in the `X-API-Key` header. Create keys in the Herd Security dashboard under Settings > API Keys.\n\n\n    **Scopes.** A key holds one or more read scopes, and every operation names the one scope it requires. A key without that scope gets a 403 (`ForbiddenError`). The scopes, with the permissions behind each:\n\n\n    - `content.read`: needs `training.view` + `track.view`\n\n    - `users.'\n  sources:\n  - openapi/herdsecurity-io-openapi.yml\n  key_format: herd_<keyId>_<secret>\n  key_prefix: herd_\n  expiry:\
  \ 30, 90 or 365 days, or never\n  failure:\n    '401': missing, malformed, inactive, expired or deleted key\n    '403': API key lacks the required scope\n  surface: REST /api/v1\n- name: HerdMCPOAuth\n  type: oauth2\n  surface: MCP https://api.herdsecurity.io/mcp\n  flows:\n  - authorizationCode\n  pkce: true\n  dynamic_client_registration: true\n  authorization_server: https://api.herdsecurity.io\n  protected_resource_metadata: https://api.herdsecurity.io/.well-known/oauth-protected-resource\n  note: 'MCP tokens are separate from API keys: they do not authenticate against /api/v1, and an API key does not authenticate against /mcp.'\n  docs: https://herd-security.gitbook.io/herd-security-docs/api-documentation/mcp-server\n- name: SCIMToken\n  type: http\n  scheme: bearer\n  surface: SCIM https://api.herdsecurity.io/scim/v2\n  note: self-serve SCIM tokens created in Settings\n  docs: https://herd-security.gitbook.io/herd-security-docs/setup-and-integrations/settings/scim-provisioning\n\
  docs: https://herd-security.gitbook.io/herd-security-docs/api-documentation/authentication\n"
source_yaml_url: https://artifacts.apis.io/herdsecurity-io/authentication/herdsecurity-io-authentication.yml
summary_line: apiKey/oauth2/http · 3 schemes
tags:
- Company
- Security Awareness Training
- Phishing Simulation
- Human Risk Management
- AI Governance
- Compliance
- MCP
- SCIM
---
