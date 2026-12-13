---
anonymous_access: false
api_key_in: []
api_specs:
- filename: easycoexistence-com-automations-api-openapi.yml
  format: yaml
  label: easyCoexistence Automations API
  slug: easycoexistence-com-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycoexistence-com/openapi/easycoexistence-com-automations-api-openapi.yml
- filename: easycoexistence-com-connect-sessions-api-openapi.yml
  format: yaml
  label: easyCoexistence Connect sessions API
  slug: easycoexistence-com-connect-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycoexistence-com/openapi/easycoexistence-com-connect-sessions-api-openapi.yml
- filename: easycoexistence-com-events-api-openapi.yml
  format: yaml
  label: easyCoexistence Events API
  slug: easycoexistence-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycoexistence-com/openapi/easycoexistence-com-events-api-openapi.yml
- filename: easycoexistence-com-numbers-api-openapi.yml
  format: yaml
  label: easyCoexistence Numbers API
  slug: easycoexistence-com-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycoexistence-com/openapi/easycoexistence-com-numbers-api-openapi.yml
- filename: easycoexistence-com-posts-api-openapi.yml
  format: yaml
  label: easyCoexistence Posts API
  slug: easycoexistence-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycoexistence-com/openapi/easycoexistence-com-posts-api-openapi.yml
- filename: easycoexistence-com-social-channels-api-openapi.yml
  format: yaml
  label: easyCoexistence Social channels API
  slug: easycoexistence-com-social-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycoexistence-com/openapi/easycoexistence-com-social-channels-api-openapi.yml
auth_types: []
description: Partner API authentication uses a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: easyCoexistence Authentication
name_suffix: Authentication
oauth_flows: []
overview: easyCoexistence declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: easyCoexistence
provider_slug: easycoexistence-com
scheme_count: 1
schemes:
- evidence: 'Every Partner API request carries the account''s secret key in the header Authorization: Bearer ec_live_…, sent from your server.'
  header: Authorization
  how_to_obtain: Create the key in the dashboard under Profile → Developers or via the create_api_key tool; the full key is shown once.
  location: header
  name: Bearer
  type: http-bearer
slug: easycoexistence-com-authentication
source_filename: easycoexistence-com-authentication.yml
source_heading: Authentication Profile
source_url: https://easycoexistence.com/docs/template-categories
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://easycoexistence.com/docs/template-categories\nsources:\n- https://easycoexistence.com/docs/template-categories\n- https://easycoexistence.com/how-ai-agents-connect-to-social-media\n- https://easycoexistence.com/docs/platforms/api-keys\n- https://easycoexistence.com/docs/platforms/multi-tenant-social-media-api\ndescription: Partner API authentication uses a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Every Partner API request carries the account''s secret key in the header Authorization: Bearer ec_live_…, sent from your server.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create the key in the dashboard under Profile → Developers or via the create_api_key tool; the full key is shown once.\nnote: No OAuth2, apiKey, or other authentication schemes are documented on the provided pages.\ndocs: https://easycoexistence.com/docs/template-categories\n"
source_yaml_url: https://artifacts.apis.io/easycoexistence-com/authentication/easycoexistence-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Social Media
- AI Integration
- MCP Server
- Automation
---
