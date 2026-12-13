---
anonymous_access: false
api_key_in: []
api_specs:
- filename: scribetoany-com-files-api-openapi.yml
  format: yaml
  label: ScribeToAny Files API
  slug: scribetoany-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribetoany-com/openapi/scribetoany-com-files-api-openapi.yml
- filename: scribetoany-com-me-api-openapi.yml
  format: yaml
  label: ScribeToAny Me API
  slug: scribetoany-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribetoany-com/openapi/scribetoany-com-me-api-openapi.yml
- filename: scribetoany-com-transcriptions-api-openapi.yml
  format: yaml
  label: ScribeToAny Transcriptions API
  slug: scribetoany-com-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribetoany-com/openapi/scribetoany-com-transcriptions-api-openapi.yml
- filename: scribetoany-com-usage-api-openapi.yml
  format: yaml
  label: ScribeToAny Usage API
  slug: scribetoany-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribetoany-com/openapi/scribetoany-com-usage-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: ScribeToAny Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: ScribeToAny secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: ScribeToAny
provider_slug: scribetoany-com
scheme_count: 1
schemes:
- description: Authorization code with PKCE (S256). Register a client at https://scribetoany.com/api/auth/mcp/register (RFC 7591). Request offline_access for a refresh token.
  flows:
  - authorizationUrl: https://scribetoany.com/api/auth/mcp/authorize
    flow: authorizationCode
    scopes: 4
    tokenUrl: https://scribetoany.com/api/auth/mcp/token
  name: oauth2
  sources:
  - openapi/scribetoany-com-openapi.json
  type: oauth2
slug: scribetoany-com-authentication
source_filename: scribetoany-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/scribetoany-com-openapi.json\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://scribetoany.com/api/auth/mcp/authorize\n    tokenUrl: https://scribetoany.com/api/auth/mcp/token\n    scopes: 4\n  description: Authorization code with PKCE (S256). Register a client at https://scribetoany.com/api/auth/mcp/register\n    (RFC 7591). Request offline_access for a refresh token.\n  sources:\n  - openapi/scribetoany-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/scribetoany-com/authentication/scribetoany-com-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- Artificial Intelligence
- Transcription
- Translation
- Audio
---
