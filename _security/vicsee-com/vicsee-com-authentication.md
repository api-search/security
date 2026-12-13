---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vicsee-com-openapi-generated.yml
  format: yaml
  label: VicSee API
  slug: vicsee-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vicsee-com/openapi/_ae-authored/vicsee-com-openapi-generated.yml
auth_types: []
description: Secure authentication for VicSee API using Bearer tokens. Get your API key from the dashboard, manage multiple keys, and implement proper authorization headers for all requests.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: VicSee Authentication
name_suffix: Authentication
oauth_flows: []
overview: VicSee declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: VicSee
provider_slug: vicsee-com
scheme_count: 1
schemes:
- evidence: 'Include your API key in the Authorization header as a Bearer token:'
  header: Authorization
  how_to_obtain: Sign in to your VicSee account, go to Dashboard → API Keys, click Create API Key, and copy the generated key (starts with sk-).
  location: header
  name: Bearer
  type: http-bearer
slug: vicsee-com-authentication
source_filename: vicsee-com-authentication.yml
source_heading: Authentication Profile
source_url: https://vicsee.com/docs/api/authentication
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://vicsee.com/docs/api/authentication\nsources:\n- https://vicsee.com/docs/api/authentication\n- https://vicsee.com/docs/api/authentication\n- https://vicsee.com/docs\ndescription: Secure authentication for VicSee API using Bearer tokens. Get your API key from the dashboard, manage multiple keys, and implement\n  proper authorization headers for all requests.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Include your API key in the Authorization header as a Bearer token:'\n  location: header\n  header: Authorization\n  how_to_obtain: Sign in to your VicSee account, go to Dashboard → API Keys, click Create API Key, and copy the generated key (starts with sk-).\ndocs: https://vicsee.com/docs/api/authentication\n"
source_yaml_url: https://artifacts.apis.io/vicsee-com/authentication/vicsee-com-authentication.yml
summary_line: 1 scheme
tags:
- AI Video Generator
- AI Image Generator
- Product Photography
- Marketing Visuals
- Brand Assets
- Creators
- Developers
---
