---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tripo-ai-openapi-generated.yml
  format: yaml
  label: Tripo AI API
  slug: tripo-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripo-ai/openapi/_ae-authored/tripo-ai-openapi-generated.yml
auth_types: []
description: Authentication for Tripo AI API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Tripo AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tripo AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Tripo AI
provider_slug: tripo-ai
scheme_count: 1
schemes:
- evidence: All Tripo API requests must include an API Key in the HTTP request header for authentication.
  header: Authorization
  how_to_obtain: Log in to the Tripo Console, open the "API Keys" page, click "Create Key" to generate a new API Key, then copy and store it securely.
  location: header
  name: Authorization
  type: http-bearer
slug: tripo-ai-authentication
source_filename: tripo-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.tripo3d.ai/en/docs/authentication.md
source_yaml: "generated: '2026-12-12'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.tripo3d.ai/en/docs/authentication.md\nsources:\n- https://developers.tripo3d.ai/en/docs/authentication.md\n- https://developers.tripo3d.ai/en/docs/authentication\n- https://developers.tripo3d.ai/en/auth/login?return_to=%2Fen%2Fkeys\n- https://developers.tripo3d.com/en/docs/authentication\ndescription: Authentication for Tripo AI API\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: All Tripo API requests must include an API Key in the HTTP request header for authentication.\n  location: header\n  header: Authorization\n  how_to_obtain: Log in to the Tripo Console, open the \"API Keys\" page, click \"Create Key\" to generate a new API Key, then copy and store it securely.\nnote: No OAuth2 flows are documented.\ndocs: https://developers.tripo3d.ai/en/docs/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/tripo-ai/authentication/tripo-ai-authentication.yml
summary_line: 1 scheme
tags:
- 3D
- Generative AI
- 3D Modeling
- Text-to-3D
- Image-to-3D
- Rigging
- Animation
- Texturing
- Game Development
- Creative Tools
- Artificial Intelligence
- Generation
- Mesh
---
