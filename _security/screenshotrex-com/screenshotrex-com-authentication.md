---
anonymous_access: false
api_key_in: []
api_specs:
- filename: screenshotrex-com-openapi-generated.yml
  format: yaml
  label: ScreenshotRex API
  slug: screenshotrex-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenshotrex-com/openapi/_ae-authored/screenshotrex-com-openapi-generated.yml
auth_types: []
description: Authentication uses an API key stored as a bearer token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ScreenshotRex Authentication
name_suffix: Authentication
oauth_flows: []
overview: ScreenshotRex declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ScreenshotRex
provider_slug: screenshotrex-com
scheme_count: 1
schemes:
- evidence: 'curl ''https://screenshotrex.com/api/screenshot'' \ -H "Authorization: Bearer $OSA_TOKEN" \ -H ''Content-Type: application/json'' \ --data ''{"url":"https://example.com"}'''
  header: Authorization
  how_to_obtain: Create a free account, verify email, and create an API key on the API keys page.
  location: header
  name: Bearer
  type: http-bearer
slug: screenshotrex-com-authentication
source_filename: screenshotrex-com-authentication.yml
source_heading: Authentication Profile
source_url: https://screenshotrex.com/login
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://screenshotrex.com/login\nsources:\n- https://screenshotrex.com/login\n- https://screenshotrex.com/product/quickstart\ndescription: Authentication uses an API key stored as a bearer token.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'curl ''https://screenshotrex.com/api/screenshot'' \\ -H \"Authorization: Bearer $OSA_TOKEN\" \\ -H ''Content-Type: application/json''\n    \\ --data ''{\"url\":\"https://example.com\"}'''\n  location: header\n  header: Authorization\n  how_to_obtain: Create a free account, verify email, and create an API key on the API keys page.\ndocs: https://screenshotrex.com/login\n"
source_yaml_url: https://artifacts.apis.io/screenshotrex-com/authentication/screenshotrex-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Screenshots
- Web
- Automation
---
