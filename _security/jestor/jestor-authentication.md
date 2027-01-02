---
anonymous_access: false
api_key_in: []
api_specs:
- filename: jestor-object-api-openapi.yml
  format: yaml
  label: Jestor Object API
  slug: jestor-object-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jestor/openapi/jestor-object-api-openapi.yml
- filename: jestor-org-api-openapi.yml
  format: yaml
  label: Jestor Org API
  slug: jestor-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jestor/openapi/jestor-org-api-openapi.yml
- filename: jestor-uploads-api-openapi.yml
  format: yaml
  label: Jestor Uploads API
  slug: jestor-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jestor/openapi/jestor-uploads-api-openapi.yml
auth_types: []
description: Authentication uses an API token that can be sent via query parameter, HTTP header, or request body.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Jestor Authentication
name_suffix: Authentication
oauth_flows: []
overview: Jestor declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Jestor
provider_slug: jestor
scheme_count: 3
schemes:
- evidence: All requests must be authenticated using an API token.
  how_to_obtain: You can get your API Token by accessing the lowcode area (API Tokens page).
  location: query
  name: API Token
  type: apiKey
- evidence: All requests must be authenticated using an API token.
  how_to_obtain: You can get your API Token by accessing the lowcode area (API Tokens page).
  location: body
  name: API Token
  type: apiKey
- evidence: All requests must be authenticated using an API token.
  header: Authorization
  how_to_obtain: You can get your API Token by accessing the lowcode area (API Tokens page).
  location: header
  name: API Token
  type: http-bearer
slug: jestor-authentication
source_filename: jestor-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.jestor.com/docs/mfa-multi-factor-authentication.md
source_yaml: "generated: '2026-12-17'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.jestor.com/docs/mfa-multi-factor-authentication.md\nsources:\n- https://docs.jestor.com/docs/mfa-multi-factor-authentication.md\n- https://docs.jestor.com/reference/authentication.md\n- https://docs.jestor.com/docs/api-and-tokens.md\n- https://docs.jestor.com/reference/getting-started-with-your-api.md\ndescription: Authentication uses an API token that can be sent via query parameter, HTTP header, or request body.\nschemes:\n- type: apiKey\n  name: API Token\n  evidence: All requests must be authenticated using an API token.\n  location: query\n  how_to_obtain: You can get your API Token by accessing the lowcode area (API Tokens page).\n- type: apiKey\n  name: API Token\n  evidence: All requests must be authenticated using an API token.\n  location: body\n  how_to_obtain: You can get your API Token by accessing the lowcode area (API Tokens page).\n- type: http-bearer\n\
  \  name: API Token\n  evidence: All requests must be authenticated using an API token.\n  location: header\n  header: Authorization\n  how_to_obtain: You can get your API Token by accessing the lowcode area (API Tokens page).\nnote: No OAuth2, JWT, HMAC, MTLS, or other authentication schemes are documented.\ndocs: https://docs.jestor.com/docs/mfa-multi-factor-authentication.md\n"
source_yaml_url: https://artifacts.apis.io/jestor/authentication/jestor-authentication.yml
summary_line: 3 schemes
tags:
- ERP Integration
- Workflow Automation
- AI Agents
- Custom Apps
- Business Operations
---
