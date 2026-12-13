---
anonymous_access: false
api_key_in: []
api_specs:
- filename: scribase-com-openapi-generated.yml
  format: yaml
  label: Scribase API
  slug: scribase-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribase-com/openapi/_ae-authored/scribase-com-openapi-generated.yml
auth_types: []
description: Authentication methods for Scribase API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Scribase Authentication
name_suffix: Authentication
oauth_flows: []
overview: Scribase declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Scribase
provider_slug: scribase-com
scheme_count: 2
schemes:
- evidence: 'Every `/v1` call carries `Authorization: Bearer <credential>`.'
  header: Authorization
  location: header
  name: Bearer
  type: http-bearer
- evidence: This is the OAuth 2.0 Device Authorization Grant ([RFC 8628](https://www.rfc-editor.org/rfc/rfc8628)).
  how_to_obtain: POST /v1/oauth/device/code to obtain a device_code and user_code, then poll POST /v1/oauth/token with grant_type urn:ietf:params:oauth:grant-type:device_code.
  name: OAuth Device Flow
  scopes:
  - org:read
  - project:read
  - project:write
  - project:admin
  - project:<id>:read
  - project:<id>:write
  - project:<id>:admin
  - sql:read
  - sql:write
  - migrations:write
  - functions:deploy
  - branches:write
  - keys:secret
  token_url: https://api.scribase.com/v1/oauth/token
  type: oauth2
slug: scribase-com-authentication
source_filename: scribase-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.scribase.com/docs/api/tokens.md
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.scribase.com/docs/api/tokens.md\nsources:\n- https://docs.scribase.com/docs/api/tokens.md\n- https://docs.scribase.com/docs/api/device-login.md\n- https://docs.scribase.com/docs/api/environment-keys.md\n- https://scribase.com/postgres-errors/28p01.md\ndescription: Authentication methods for Scribase API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Every `/v1` call carries `Authorization: Bearer <credential>`.'\n  location: header\n  header: Authorization\n- type: oauth2\n  name: OAuth Device Flow\n  evidence: This is the OAuth 2.0 Device Authorization Grant ([RFC 8628](https://www.rfc-editor.org/rfc/rfc8628)).\n  token_url: https://api.scribase.com/v1/oauth/token\n  scopes:\n  - org:read\n  - project:read\n  - project:write\n  - project:admin\n  - project:<id>:read\n  - project:<id>:write\n  - project:<id>:admin\n  - sql:read\n  - sql:write\n  - migrations:write\n\
  \  - functions:deploy\n  - branches:write\n  - keys:secret\n  how_to_obtain: POST /v1/oauth/device/code to obtain a device_code and user_code, then poll POST /v1/oauth/token with grant_type urn:ietf:params:oauth:grant-type:device_code.\ndocs: https://docs.scribase.com/docs/api/tokens.md\n"
source_yaml_url: https://artifacts.apis.io/scribase-com/authentication/scribase-com-authentication.yml
summary_line: 2 schemes
tags:
- Backend
- Artificial Intelligence
- Serverless
- Database
- Authentication
---
