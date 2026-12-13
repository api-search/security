---
anonymous_access: false
api_key_in: []
api_specs:
- filename: hyperspell-actions-api-openapi.yml
  format: yaml
  label: Hyperspell Actions API
  slug: hyperspell-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-actions-api-openapi.yml
- filename: hyperspell-authentication-api-openapi.yml
  format: yaml
  label: Hyperspell Authentication API
  slug: hyperspell-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-authentication-api-openapi.yml
- filename: hyperspell-connections-api-openapi.yml
  format: yaml
  label: Hyperspell Connections API
  slug: hyperspell-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-connections-api-openapi.yml
- filename: hyperspell-device-auth-api-openapi.yml
  format: yaml
  label: Hyperspell Device Auth API
  slug: hyperspell-device-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-device-auth-api-openapi.yml
- filename: hyperspell-emotional-state-api-openapi.yml
  format: yaml
  label: Hyperspell Emotional State API
  slug: hyperspell-emotional-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-emotional-state-api-openapi.yml
- filename: hyperspell-entities-api-openapi.yml
  format: yaml
  label: Hyperspell Entities API
  slug: hyperspell-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-entities-api-openapi.yml
- filename: hyperspell-evaluation-api-openapi.yml
  format: yaml
  label: Hyperspell Evaluation API
  slug: hyperspell-evaluation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-evaluation-api-openapi.yml
- filename: hyperspell-folder-policies-api-openapi.yml
  format: yaml
  label: Hyperspell Folder Policies API
  slug: hyperspell-folder-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-folder-policies-api-openapi.yml
- filename: hyperspell-folders-api-openapi.yml
  format: yaml
  label: Hyperspell Folders API
  slug: hyperspell-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-folders-api-openapi.yml
- filename: hyperspell-integrations-api-openapi.yml
  format: yaml
  label: Hyperspell Integrations API
  slug: hyperspell-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-integrations-api-openapi.yml
- filename: hyperspell-live-api-openapi.yml
  format: yaml
  label: Hyperspell Live API
  slug: hyperspell-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-live-api-openapi.yml
- filename: hyperspell-memories-api-openapi.yml
  format: yaml
  label: Hyperspell Memories API
  slug: hyperspell-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-memories-api-openapi.yml
- filename: hyperspell-messages-api-openapi.yml
  format: yaml
  label: Hyperspell Messages API
  slug: hyperspell-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-messages-api-openapi.yml
- filename: hyperspell-oauth-api-openapi.yml
  format: yaml
  label: Hyperspell OAuth API
  slug: hyperspell-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-oauth-api-openapi.yml
- filename: hyperspell-traces-api-openapi.yml
  format: yaml
  label: Hyperspell Traces API
  slug: hyperspell-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-traces-api-openapi.yml
- filename: hyperspell-users-api-openapi.yml
  format: yaml
  label: Hyperspell Users API
  slug: hyperspell-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-users-api-openapi.yml
- filename: hyperspell-vault-api-openapi.yml
  format: yaml
  label: Hyperspell Vault API
  slug: hyperspell-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-vault-api-openapi.yml
auth_types: []
description: Authentication schemes for Hyperspell API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Hyperspell Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hyperspell declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Hyperspell
provider_slug: hyperspell
scheme_count: 1
schemes:
- evidence: API Key or JWT User Token. If using an API Key, set the X-As-User header to act as a specific user. A JWT User Token is always scoped to a specific user.
  header: Authorization
  location: header
  name: APIKey
  type: http-bearer
slug: hyperspell-authentication
source_filename: hyperspell-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.hyperspell.com/api-reference/authentication/get-a-user-token.md
source_yaml: "generated: '2026-12-09'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.hyperspell.com/api-reference/authentication/get-a-user-token.md\nsources:\n- https://docs.hyperspell.com/api-reference/authentication/get-a-user-token.md\n- https://docs.hyperspell.com/api-reference/authentication/get-basic-user-data.md\n- https://docs.hyperspell.com/api-reference/authentication/delete-user.md\n- https://docs.hyperspell.com/api-reference/oauth/issue-a-one-time-exchange-code-for-the-current-user-jwt.md\ndescription: Authentication schemes for Hyperspell API\nschemes:\n- type: http-bearer\n  name: APIKey\n  evidence: API Key or JWT User Token. If using an API Key, set the X-As-User header to act as a specific user. A JWT User Token is always scoped\n    to a specific user.\n  location: header\n  header: Authorization\nnote: All endpoints use the same security scheme defined in the OpenAPI components.securitySchemes section.\ndocs: https://docs.hyperspell.com/api-reference/authentication/get-a-user-token.md\n"
source_yaml_url: https://artifacts.apis.io/hyperspell/authentication/hyperspell-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Memory
- Retrieval
- Search
- Knowledge Management
- MCP
- Agents
---
