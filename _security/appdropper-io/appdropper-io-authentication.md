---
anonymous_access: false
api_key_in: []
api_specs:
- filename: appdropper-io-openapi-generated.yml
  format: yaml
  label: App Dropper REST API
  slug: app-dropper-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appdropper-io/openapi/_ae-authored/appdropper-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: App Dropper Authentication
name_suffix: Authentication
oauth_flows: []
overview: App Dropper declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: App Dropper
provider_slug: appdropper-io
scheme_count: 2
schemes:
- description: 'Generated under Settings -> API tokens; shown once, stored hashed. Covers all apps (including new ones its uploads create) or a chosen set of apps. Carries exactly one scope, upload:builds: it cannot delete builds, manage testers, read billing, or mint further tokens. Default validity 90 days.'
  header: 'Authorization: Bearer $APPDROPPER_TOKEN'
  introspection: GET /v1/me
  name: API token
  rotation: POST /v1/tokens/rotate issues a replacement with the same name, apps and validity window and revokes the current token immediately.
  scheme: bearer
  scopes:
  - upload:builds
  token_prefix: adp_
  type: http
- description: npx appdropper login opens a browser page where the user approves the machine; the token is saved to ~/.appdropper/config and reused by the CLI and MCP server.
  name: appdropper login
  type: browser-approval-login
slug: appdropper-io-authentication
source_filename: appdropper-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: App Dropper authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://appdropper.io/help/api\n- https://appdropper.io/help/ci-cd-uploads\n- https://appdropper.io/help/cli\ndocs: https://appdropper.io/help/api\nschemes:\n- type: http\n  scheme: bearer\n  name: API token\n  header: 'Authorization: Bearer $APPDROPPER_TOKEN'\n  token_prefix: adp_\n  scopes:\n  - upload:builds\n  description: 'Generated under Settings -> API tokens; shown once, stored hashed. Covers all apps (including new ones its uploads create) or a chosen set of apps. Carries exactly one scope, upload:builds: it cannot delete builds, manage testers, read billing, or mint further tokens. Default validity 90 days.'\n  rotation: POST /v1/tokens/rotate issues a replacement with the same name, apps and validity window and revokes the current token immediately.\n  introspection: GET /v1/me\n- type: browser-approval-login\n  name: appdropper login\n  description: npx appdropper login opens\
  \ a browser page where the user approves the machine; the token is saved to ~/.appdropper/config and reused by the CLI and MCP server.\nunauthenticated:\n- GET /v1/qr/{share_id}.png\nenv_vars:\n- APPDROPPER_TOKEN\noauth: false\n"
source_yaml_url: https://artifacts.apis.io/appdropper-io/authentication/appdropper-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Mobile App Distribution
- Beta Testing
- CI/CD
- Developer Tools
- MCP
- Android
- iOS
---
