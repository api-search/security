---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ulazai-com-openapi-generated.yml
  format: yaml
  label: UlazAI API
  slug: ulazai-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ulazai-com/openapi/_ae-authored/ulazai-com-openapi-generated.yml
auth_types: []
description: Image and video API endpoints support API-key authentication. For external integrations, use an API key with the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: UlazAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: UlazAI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: UlazAI
provider_slug: ulazai-com
scheme_count: 1
schemes:
- evidence: Image and video API endpoints support API-key authentication. For external integrations, use an API key with the Authorization header.
  header: Authorization
  how_to_obtain: Create an API key in your dashboard, or via POST /api/api-keys/ while authenticated.
  location: header
  name: API key
  type: apiKey
slug: ulazai-com-authentication
source_filename: ulazai-com-authentication.yml
source_heading: Authentication Profile
source_url: https://ulazai.com/docs/authentication/
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://ulazai.com/docs/authentication/\nsources:\n- https://ulazai.com/docs/authentication/\n- https://ulazai.com/nl/docs/authentication/\n- https://ulazai.com/de/docs/authentication/\n- https://ulazai.com/fr/docs/authentication/\ndescription: Image and video API endpoints support API-key authentication. For external integrations, use an API key with the Authorization header.\nschemes:\n- type: apiKey\n  name: API key\n  evidence: Image and video API endpoints support API-key authentication. For external integrations, use an API key with the Authorization header.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in your dashboard, or via POST /api/api-keys/ while authenticated.\nnote: 'The backend accepts multiple Authorization header formats: \"Authorization: Bearer YOUR_API_KEY\", \"Authorization: Token YOUR_API_KEY\", and\n  \"Authorization: YOUR_API_KEY\"\
  .'\ndocs: https://ulazai.com/docs/authentication/\n"
source_yaml_url: https://artifacts.apis.io/ulazai-com/authentication/ulazai-com-authentication.yml
summary_line: 1 scheme
tags:
- AI Image Generation
- AI Video Generation
- AI Music Generation
- Creative Studio
- Credits wallet
- Creators
- Marketers
---
