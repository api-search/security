---
anonymous_access: false
api_key_in: []
api_specs:
- filename: textmine-com-openapi-generated.yml
  format: yaml
  label: TextMine API
  slug: textmine-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmine-com/openapi/_ae-authored/textmine-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: TextMine Authentication
name_suffix: Authentication
oauth_flows: []
overview: TextMine declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: TextMine
provider_slug: textmine-com
scheme_count: 2
schemes:
- evidence: 'Bearer token (`tm_<key>`). Use `Authorization: Bearer tm_<key>` for API-key access to `/v3/**` endpoints.'
  header: Authorization
  location: header
  name: bearerApiKey
  type: http-bearer
- evidence: Bearer token (JWT). Auth0 user-session JWT used by the TextMine web app, for endpoints such as API-key creation.
  header: Authorization
  location: header
  name: webSessionBearer
  type: http-bearer
slug: textmine-com-authentication
source_filename: textmine-com-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.textmine.com/reference/authorizeintegrationprovider.md
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.textmine.com/reference/authorizeintegrationprovider.md\nsources:\n- https://developers.textmine.com/reference/authorizeintegrationprovider.md\n- https://developers.textmine.com/reference/handleintegrationoauthcallback.md\n- https://developers.textmine.com/reference/createownapikey.md\n- https://developers.textmine.com/api-reference/post-azuretenantid-oauth2-v2-0-token.md\nschemes:\n- type: http-bearer\n  name: bearerApiKey\n  evidence: 'Bearer token (`tm_<key>`). Use `Authorization: Bearer tm_<key>` for API-key access to `/v3/**` endpoints.'\n  location: header\n  header: Authorization\n- type: http-bearer\n  name: webSessionBearer\n  evidence: Bearer token (JWT). Auth0 user-session JWT used by the TextMine web app, for endpoints such as API-key creation.\n  location: header\n  header: Authorization\nnote: No OAuth2 flows are documented on the provided pages.\n\
  docs: https://developers.textmine.com/reference/authorizeintegrationprovider.md\n"
source_yaml_url: https://artifacts.apis.io/textmine-com/authentication/textmine-com-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Document Processing
- Financial Services
- Compliance
- Automation
---
