---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pickfu-com-api-keys-api-openapi.yml
  format: yaml
  label: PickFu Api Keys API
  slug: pickfu-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-api-keys-api-openapi.yml
- filename: pickfu-com-help-api-openapi.yml
  format: yaml
  label: PickFu Help API
  slug: pickfu-com-help-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-help-api-openapi.yml
- filename: pickfu-com-media-api-openapi.yml
  format: yaml
  label: PickFu Media API
  slug: pickfu-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-media-api-openapi.yml
- filename: pickfu-com-playbooks-api-openapi.yml
  format: yaml
  label: PickFu Playbooks API
  slug: pickfu-com-playbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-playbooks-api-openapi.yml
- filename: pickfu-com-projects-api-openapi.yml
  format: yaml
  label: PickFu Projects API
  slug: pickfu-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-projects-api-openapi.yml
- filename: pickfu-com-responses-api-openapi.yml
  format: yaml
  label: PickFu Responses API
  slug: pickfu-com-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-responses-api-openapi.yml
- filename: pickfu-com-semantic-search-api-openapi.yml
  format: yaml
  label: PickFu Semantic Search API
  slug: pickfu-com-semantic-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-semantic-search-api-openapi.yml
- filename: pickfu-com-surveys-api-openapi.yml
  format: yaml
  label: PickFu Surveys API
  slug: pickfu-com-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-surveys-api-openapi.yml
- filename: pickfu-com-tags-api-openapi.yml
  format: yaml
  label: PickFu Tags API
  slug: pickfu-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-tags-api-openapi.yml
- filename: pickfu-com-templates-api-openapi.yml
  format: yaml
  label: PickFu Templates API
  slug: pickfu-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-templates-api-openapi.yml
- filename: pickfu-com-traits-api-openapi.yml
  format: yaml
  label: PickFu Traits API
  slug: pickfu-com-traits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-traits-api-openapi.yml
- filename: pickfu-com-users-api-openapi.yml
  format: yaml
  label: PickFu Users API
  slug: pickfu-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-users-api-openapi.yml
auth_types: []
description: 'PickFu v2 API accepts two kinds of Bearer credentials: API keys (sk_live_…) and OAuth access tokens. Both are sent in the Authorization header.'
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PickFu Authentication
name_suffix: Authentication
oauth_flows: []
overview: PickFu declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PickFu
provider_slug: pickfu-com
scheme_count: 1
schemes:
- evidence: 'Both go in the Authorization header: Authorization: Bearer sk_live_your_key_here'
  header: Authorization
  how_to_obtain: Create a v2 API key in Settings → API keys.
  location: header
  name: Authorization
  type: apiKey
slug: pickfu-com-authentication
source_filename: pickfu-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.pickfu.com/docs/api-reference/v2/authentication
source_yaml: "generated: '2026-11-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.pickfu.com/docs/api-reference/v2/authentication\nsources:\n- https://www.pickfu.com/docs/api-reference/v2/authentication\n- https://www.pickfu.com/docs/authentication\n- https://www.pickfu.com/docs/integrations/build-with-oauth\n- https://www.pickfu.com/docs/integrations/mcp-server\ndescription: 'PickFu v2 API accepts two kinds of Bearer credentials: API keys (sk_live_…) and OAuth access tokens. Both are sent in the Authorization\n  header.'\nschemes:\n- type: apiKey\n  name: Authorization\n  evidence: 'Both go in the Authorization header: Authorization: Bearer sk_live_your_key_here'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a v2 API key in Settings → API keys.\nnote: OAuth flow URLs, token/authorize endpoints, and scopes are not listed on the authentication page, so OAuth details are marked as absent.\n  1 extracted row(s) were dropped because\
  \ their quote was not on the page.\ndocs: https://www.pickfu.com/docs/api-reference/v2/authentication\n"
source_yaml_url: https://artifacts.apis.io/pickfu-com/authentication/pickfu-com-authentication.yml
summary_line: 1 scheme
tags:
- Consumer Research
- Marketing
- Artificial Intelligence
- Surveys
- Real People
---
