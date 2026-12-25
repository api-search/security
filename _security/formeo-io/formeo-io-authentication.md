---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: formeo-io-docs-api-openapi.yml
  format: yaml
  label: Formeo Docs API
  slug: formeo-io-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formeo-io/openapi/formeo-io-docs-api-openapi.yml
- filename: formeo-io-document-records-api-openapi.yml
  format: yaml
  label: Formeo Document records API
  slug: formeo-io-document-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formeo-io/openapi/formeo-io-document-records-api-openapi.yml
- filename: formeo-io-document-templates-api-openapi.yml
  format: yaml
  label: Formeo Document templates API
  slug: formeo-io-document-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formeo-io/openapi/formeo-io-document-templates-api-openapi.yml
- filename: formeo-io-documents-api-openapi.yml
  format: yaml
  label: Formeo Documents API
  slug: formeo-io-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formeo-io/openapi/formeo-io-documents-api-openapi.yml
- filename: formeo-io-forms-api-openapi.yml
  format: yaml
  label: Formeo Forms API
  slug: formeo-io-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formeo-io/openapi/formeo-io-forms-api-openapi.yml
- filename: formeo-io-public-api-openapi.yml
  format: yaml
  label: Formeo Public API
  slug: formeo-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formeo-io/openapi/formeo-io-public-api-openapi.yml
- filename: formeo-io-submissions-api-openapi.yml
  format: yaml
  label: Formeo Submissions API
  slug: formeo-io-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formeo-io/openapi/formeo-io-submissions-api-openapi.yml
- filename: formeo-io-templates-api-openapi.yml
  format: yaml
  label: Formeo Templates API
  slug: formeo-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formeo-io/openapi/formeo-io-templates-api-openapi.yml
- filename: formeo-io-webhooks-api-openapi.yml
  format: yaml
  label: Formeo Webhooks API
  slug: formeo-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formeo-io/openapi/formeo-io-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Formeo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Formeo secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Formeo
provider_slug: formeo-io
scheme_count: 2
schemes:
- bearerFormat: fmo_ API key
  description: 'Organization API key: `fmo_` followed by 43 letters, digits, `-` or `_` (47 characters). Created in the dashboard (Developer → API Keys). A key acts only on its own organization and only with its scopes; each operation lists the one scope it needs. A key is a secret for server-side code only: never put it in browser or front-end code, a mobile app, a public repository or an iframe URL. Call the AP'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/formeo-io-openapi.yml
  type: http
- description: 'Dashboard session cookie, set when a person signs in to the dashboard (also needs its signature cookie `formeo.sid.sig`). For the Formeo dashboard only: integrations, scripts and AI agents must use `bearerAuth`.'
  in: cookie
  name: sessionCookie
  parameter: formeo.sid
  sources:
  - openapi/formeo-io-openapi.yml
  type: apiKey
slug: formeo-io-authentication
source_filename: formeo-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://formeo.io/docs/authentication.md\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: fmo_ API key\n  description: 'Organization API key: `fmo_` followed by 43 letters, digits, `-` or `_` (47 characters). Created\n    in the dashboard (Developer → API Keys). A key acts only on its own organization and only with its scopes; each\n    operation lists the one scope it needs. A key is a secret for server-side code only: never put it in browser\n    or front-end code, a mobile app, a public repository or an iframe URL. Call the AP'\n  sources:\n  - openapi/formeo-io-openapi.yml\n- name: sessionCookie\n  type: apiKey\n  in: cookie\n  parameter: formeo.sid\n  description: 'Dashboard session cookie, set when a person signs in to the dashboard (also needs its signature\n    cookie `formeo.sid.sig`). For the Formeo dashboard only: integrations,\
  \ scripts and AI agents must use `bearerAuth`.'\n  sources:\n  - openapi/formeo-io-openapi.yml\ndocs: https://formeo.io/docs/authentication\nderived_from: openapi/formeo-io-openapi.yml\napi_keys:\n  format: fmo_ followed by 43 characters (letters, digits, - and _), 47 characters in total\n  header: 'Authorization: Bearer fmo_...'\n  scoping: one organization; each endpoint needs exactly one scope\n  expiry: optional expiry date set at creation, at most 2 years ahead, or none\n  rotation: Rotate creates a new key with the same name, scopes and rate limit; old key stops now (default) or after\n    a 1, 6 or 24 hour grace period\n  revocation: Revoke stops a key immediately (401 Invalid or revoked API key)\n  server_side_only: true\n  scopes:\n  - forms:read\n  - forms:write\n  - forms:delete\n  - submissions:read\n  - submissions:write\n  - submissions:delete\n  - webhooks:read\n  - webhooks:write\n  - documents:read\n  - documents:write\n  - documents:export\n  - templates:read\n  - templates:write\n\
  \  scopes_note: API key permission scopes (not OAuth); the scope-to-endpoint table is in the Scopes and endpoints\n    section.\noauth: 'The REST API takes no OAuth tokens. The documented hosted MCP endpoint (https://api.formeo.io/api/mcp) uses\n  OAuth 2.1 per the MCP authorization spec (dynamic client registration, 1-hour access token plus refresh token),\n  but the docs state it \"isn''t switched on on formeo.io yet\" and answers 404 until then. Source: https://formeo.io/docs/mcp.md#hosted-endpoint'\n"
source_yaml_url: https://artifacts.apis.io/formeo-io/authentication/formeo-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Forms
- Form Builder
- E-Signature
- Documents
- Webhooks
- No-Code
- Developer Tools
---
