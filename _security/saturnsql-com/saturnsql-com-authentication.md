---
anonymous_access: false
api_key_in: []
api_specs:
- filename: saturnsql-com-api-keys-api-openapi.yml
  format: yaml
  label: SaturnSQL API Keys API
  slug: saturnsql-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnsql-com/openapi/saturnsql-com-api-keys-api-openapi.yml
- filename: saturnsql-com-authentication-api-openapi.yml
  format: yaml
  label: SaturnSQL Authentication API
  slug: saturnsql-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnsql-com/openapi/saturnsql-com-authentication-api-openapi.yml
- filename: saturnsql-com-connections-api-openapi.yml
  format: yaml
  label: SaturnSQL Connections API
  slug: saturnsql-com-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnsql-com/openapi/saturnsql-com-connections-api-openapi.yml
- filename: saturnsql-com-context-api-openapi.yml
  format: yaml
  label: SaturnSQL Context API
  slug: saturnsql-com-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnsql-com/openapi/saturnsql-com-context-api-openapi.yml
- filename: saturnsql-com-governance-api-openapi.yml
  format: yaml
  label: SaturnSQL Governance API
  slug: saturnsql-com-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnsql-com/openapi/saturnsql-com-governance-api-openapi.yml
- filename: saturnsql-com-queries-api-openapi.yml
  format: yaml
  label: SaturnSQL Queries API
  slug: saturnsql-com-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnsql-com/openapi/saturnsql-com-queries-api-openapi.yml
- filename: saturnsql-com-reports-api-openapi.yml
  format: yaml
  label: SaturnSQL Reports API
  slug: saturnsql-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnsql-com/openapi/saturnsql-com-reports-api-openapi.yml
- filename: saturnsql-com-schedules-api-openapi.yml
  format: yaml
  label: SaturnSQL Schedules API
  slug: saturnsql-com-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnsql-com/openapi/saturnsql-com-schedules-api-openapi.yml
- filename: saturnsql-com-schema-api-openapi.yml
  format: yaml
  label: SaturnSQL Schema API
  slug: saturnsql-com-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnsql-com/openapi/saturnsql-com-schema-api-openapi.yml
auth_types: []
description: Authentication schemes for SaturnSQL
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SaturnSQL Authentication
name_suffix: Authentication
oauth_flows: []
overview: SaturnSQL declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SaturnSQL
provider_slug: saturnsql-com
scheme_count: 1
schemes:
- evidence: Auth is the user's own API key as a bearer token — no OAuth, no query-string key.
  header: Authorization
  how_to_obtain: Create an API key in the SaturnSQL settings at https://saturnsql.com/settings#api-keys.
  location: header
  name: Bearer
  scopes:
  - read
  - execute
  - write
  type: http-bearer
slug: saturnsql-com-authentication
source_filename: saturnsql-com-authentication.yml
source_heading: Authentication Profile
source_url: https://saturnsql.com/help/getting-started
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://saturnsql.com/help/getting-started\nsources:\n- https://saturnsql.com/help/getting-started\n- https://saturnsql.com/agent-setup/prompt.md\ndescription: Authentication schemes for SaturnSQL\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Auth is the user's own API key as a bearer token — no OAuth, no query-string key.\n  location: header\n  header: Authorization\n  scopes:\n  - read\n  - execute\n  - write\n  how_to_obtain: Create an API key in the SaturnSQL settings at https://saturnsql.com/settings#api-keys.\nnote: No other authentication methods (apiKey, oauth2, etc.) are documented on the provided pages.\ndocs: https://saturnsql.com/help/getting-started\n"
source_yaml_url: https://artifacts.apis.io/saturnsql-com/authentication/saturnsql-com-authentication.yml
summary_line: 1 scheme
tags:
- Database
- Collaboration
- AI Assistant
- Analytics
- Software-as-a-Service
---
