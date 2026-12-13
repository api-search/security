---
anonymous_access: false
api_key_in: []
api_specs:
- filename: semantichub-app-openapi-generated.yml
  format: yaml
  label: SemanticHub API
  slug: semantichub-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semantichub-app/openapi/_ae-authored/semantichub-app-openapi-generated.yml
auth_types: []
description: Authentication uses personal API tokens presented as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SemanticHub Authentication
name_suffix: Authentication
oauth_flows: []
overview: SemanticHub declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SemanticHub
provider_slug: semantichub-app
scheme_count: 1
schemes:
- evidence: 'Authorization : Bearer sh_your_token'
  header: Authorization
  how_to_obtain: Create a personal token in the account profile under API tokens; the token value (prefixed with sh_) is shown only once.
  location: header
  name: Bearer
  type: http-bearer
slug: semantichub-app-authentication
source_filename: semantichub-app-authentication.yml
source_heading: Authentication Profile
source_url: https://semantichub.app/docs/integrations/api-tokens
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://semantichub.app/docs/integrations/api-tokens\nsources:\n- https://semantichub.app/docs/integrations/api-tokens\ndescription: Authentication uses personal API tokens presented as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Authorization : Bearer sh_your_token'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a personal token in the account profile under API tokens; the token value (prefixed with sh_) is shown only once.\nnote: No OAuth2, apiKey, or other authentication schemes are documented on the page.\ndocs: https://semantichub.app/docs/integrations/api-tokens\n"
source_yaml_url: https://artifacts.apis.io/semantichub-app/authentication/semantichub-app-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Content Curation
- Media Monitoring
- Artificial Intelligence
- Software-as-a-Service
---
