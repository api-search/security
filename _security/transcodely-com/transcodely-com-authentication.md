---
anonymous_access: false
api_key_in: []
api_specs:
- filename: transcodely-com-openapi-generated.yml
  format: yaml
  label: Transcodely API
  slug: transcodely-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcodely-com/openapi/_ae-authored/transcodely-com-openapi-generated.yml
auth_types: []
description: Authentication schemes for Transcodely API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Transcodely Authentication
name_suffix: Authentication
oauth_flows: []
overview: Transcodely declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Transcodely
provider_slug: transcodely-com
scheme_count: 1
schemes:
- evidence: Every request to the Transcodely API must include a valid API key.
  header: Authorization
  how_to_obtain: Create an API key in the Transcodely dashboard under Settings > API Keys, or programmatically via the ApiKeyService.Create endpoint.
  location: header
  name: API Key
  type: http-bearer
slug: transcodely-com-authentication
source_filename: transcodely-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.transcodely.com/docs/getting-started/authentication
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.transcodely.com/docs/getting-started/authentication\nsources:\n- https://www.transcodely.com/docs/getting-started/authentication\n- https://www.transcodely.com/docs/core-concepts/api-keys\n- https://www.transcodely.com/docs/api-reference/api-keys\n- https://www.transcodely.com/docs/getting-started/quickstart\ndescription: Authentication schemes for Transcodely API\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: Every request to the Transcodely API must include a valid API key.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the Transcodely dashboard under Settings > API Keys, or programmatically via the ApiKeyService.Create endpoint.\nnote: No OAuth2 or other authentication schemes are documented.\ndocs: https://www.transcodely.com/docs/getting-started/authentication\n"
source_yaml_url: https://artifacts.apis.io/transcodely-com/authentication/transcodely-com-authentication.yml
summary_line: 1 scheme
tags:
- Video
- Transcoding
- Developer Tools
- Cloud
---
