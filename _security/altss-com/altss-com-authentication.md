---
anonymous_access: false
api_key_in: []
api_specs:
- filename: altss-com-commercial-catalog-json-api-openapi.yml
  format: yaml
  label: Altss Commercial Catalog.json API
  slug: altss-com-commercial-catalog-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-commercial-catalog-json-api-openapi.yml
- filename: altss-com-console-authorization-api-openapi.yml
  format: yaml
  label: Altss Console authorization API
  slug: altss-com-console-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-console-authorization-api-openapi.yml
- filename: altss-com-console-mcp-api-openapi.yml
  format: yaml
  label: Altss Console MCP API
  slug: altss-com-console-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-console-mcp-api-openapi.yml
- filename: altss-com-console-rest-api-openapi.yml
  format: yaml
  label: Altss Console REST API
  slug: altss-com-console-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-console-rest-api-openapi.yml
- filename: altss-com-data-catalog-json-api-openapi.yml
  format: yaml
  label: Altss Data Catalog.json API
  slug: altss-com-data-catalog-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-data-catalog-json-api-openapi.yml
- filename: altss-com-public-api-openapi.yml
  format: yaml
  label: Altss Public API
  slug: altss-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-public-api-openapi.yml
- filename: altss-com-public-profile-batch-reads-api-openapi.yml
  format: yaml
  label: Altss Public profile batch reads API
  slug: altss-com-public-profile-batch-reads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-public-profile-batch-reads-api-openapi.yml
- filename: altss-com-sandbox-api-openapi.yml
  format: yaml
  label: Altss Sandbox API
  slug: altss-com-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-sandbox-api-openapi.yml
- filename: altss-com-schemas-api-openapi.yml
  format: yaml
  label: Altss Schemas API
  slug: altss-com-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-schemas-api-openapi.yml
- filename: altss-com-task-catalog-json-api-openapi.yml
  format: yaml
  label: Altss Task Catalog.json API
  slug: altss-com-task-catalog-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-task-catalog-json-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: Altss Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
- x-altss-claim
- x-jwt-bearer
overview: Altss secures its APIs with http and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode, x-altss-claim, and x-jwt-bearer flow(s).
provider_name: Altss
provider_slug: altss-com
scheme_count: 3
schemes:
- description: One-hour sandbox key for GET or HEAD https://altss.com/api/v1/sandbox/me only. Never send this key to Console.
  name: SandboxBearer
  scheme: bearer
  sources:
  - openapi/altss-com-openapi.json
  type: http
- description: 'Public-client authorization code with mandatory S256 PKCE and HTTPS Client ID Metadata Documents. Only the exact MCP resource is supported. Explicit fresh human consent selects the organization and credential limits. Opaque tokens expire within one hour; no refresh, assertion or rotation. This scheme does not authorize REST operations. Generic clients must support CIMD, the resource parameter and '
  flows:
  - authorizationUrl: https://console.altss.com/v1/console/agent-auth/authorize
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://console.altss.com/v1/console/agent-auth/token
  name: ConsoleMcpOAuth2
  sources:
  - openapi/altss-com-openapi.json
  type: oauth2
- description: Console-issued bearer credential acquired through the implemented user-claimed service_auth grant or its one-time Console-issued JWT assertion rotation. These are explicitly named specification extensions, not standard authorization-code, client-credentials or device flows. Follow the authoritative auth.md guide; extension support is optional to clients.
  flows:
  - flow: x-altss-claim
    scopes: 1
    tokenUrl: https://console.altss.com/v1/console/agent-auth/token
  - flow: x-jwt-bearer
    scopes: 1
    tokenUrl: https://console.altss.com/v1/console/agent-auth/token
  name: ConsoleAgentGrant
  sources:
  - openapi/altss-com-openapi.json
  type: oauth2
slug: altss-com-authentication
source_filename: altss-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: derived\nsource: openapi/altss-com-openapi.json\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\n  - x-altss-claim\n  - x-jwt-bearer\nschemes:\n- name: SandboxBearer\n  type: http\n  scheme: bearer\n  description: One-hour sandbox key for GET or HEAD https://altss.com/api/v1/sandbox/me only.\n    Never send this key to Console.\n  sources:\n  - openapi/altss-com-openapi.json\n- name: ConsoleMcpOAuth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://console.altss.com/v1/console/agent-auth/authorize\n    tokenUrl: https://console.altss.com/v1/console/agent-auth/token\n    scopes: 1\n  description: 'Public-client authorization code with mandatory S256 PKCE and HTTPS Client ID\n    Metadata Documents. Only the exact MCP resource is supported. Explicit fresh human consent\n    selects the organization and credential limits. Opaque tokens expire within one hour; no\n    refresh,\
  \ assertion or rotation. This scheme does not authorize REST operations. Generic\n    clients must support CIMD, the resource parameter and '\n  sources:\n  - openapi/altss-com-openapi.json\n- name: ConsoleAgentGrant\n  type: oauth2\n  flows:\n  - flow: x-altss-claim\n    tokenUrl: https://console.altss.com/v1/console/agent-auth/token\n    scopes: 1\n  - flow: x-jwt-bearer\n    tokenUrl: https://console.altss.com/v1/console/agent-auth/token\n    scopes: 1\n  description: Console-issued bearer credential acquired through the implemented user-claimed\n    service_auth grant or its one-time Console-issued JWT assertion rotation. These are explicitly\n    named specification extensions, not standard authorization-code, client-credentials or device\n    flows. Follow the authoritative auth.md guide; extension support is optional to clients.\n  sources:\n  - openapi/altss-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/altss-com/authentication/altss-com-authentication.yml
summary_line: http/oauth2 · 3 schemes
tags:
- Company
- Private-Market
- Data Intelligence
- Investor
- Private Markets
- Family Offices
- Institutional Investors
- Investor Research
- MCP
---
