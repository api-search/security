---
anonymous_access: false
api_key_in: []
api_specs:
- filename: putput-io-auth-api-openapi.yml
  format: yaml
  label: PutPut Auth API
  slug: putput-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/putput-io/openapi/putput-io-auth-api-openapi.yml
- filename: putput-io-files-api-openapi.yml
  format: yaml
  label: PutPut Files API
  slug: putput-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/putput-io/openapi/putput-io-files-api-openapi.yml
- filename: putput-io-upload-api-openapi.yml
  format: yaml
  label: PutPut Upload API
  slug: putput-io-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/putput-io/openapi/putput-io-upload-api-openapi.yml
auth_types: []
description: Authentication uses a Bearer token sent in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PutPut Authentication
name_suffix: Authentication
oauth_flows: []
overview: PutPut declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PutPut
provider_slug: putput-io
scheme_count: 1
schemes:
- evidence: Missing or invalid Bearer token
  header: Authorization
  how_to_obtain: Obtain a guest token via POST /api/v1/auth/guest and include it as a Bearer token in the Authorization header for subsequent requests.
  location: header
  name: Bearer
  type: http-bearer
slug: putput-io-authentication
source_filename: putput-io-authentication.yml
source_heading: Authentication Profile
source_url: https://putput.io/docs
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://putput.io/docs\nsources:\n- https://putput.io/docs\ndescription: Authentication uses a Bearer token sent in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Missing or invalid Bearer token\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain a guest token via POST /api/v1/auth/guest and include it as a Bearer token in the Authorization header for subsequent\n    requests.\nnote: No OAuth flows, API keys, or other authentication methods are documented on the page.\ndocs: https://putput.io/docs\n"
source_yaml_url: https://artifacts.apis.io/putput-io/authentication/putput-io-authentication.yml
summary_line: 1 scheme
tags:
- File Upload
- API Service
- Cloud Storage
- Software-as-a-Service
- Shutdown
---
