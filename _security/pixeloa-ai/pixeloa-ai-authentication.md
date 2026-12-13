---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pixeloa-ai-items-api-openapi.yml
  format: yaml
  label: Pixeloa Items API
  slug: pixeloa-ai-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixeloa-ai/openapi/pixeloa-ai-items-api-openapi.yml
- filename: pixeloa-ai-me-api-openapi.yml
  format: yaml
  label: Pixeloa Me API
  slug: pixeloa-ai-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixeloa-ai/openapi/pixeloa-ai-me-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Pixeloa Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pixeloa secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Pixeloa
provider_slug: pixeloa-ai
scheme_count: 1
schemes:
- bearerFormat: pxk_live_…
  description: 'Create keys in the dashboard under Account → API keys. Send as `Authorization: Bearer pxk_live_…`. Scopes: read_catalog (Read items, catalogs and their public links); write_catalog (Create catalogs; add, remove and reorder catalog items); upload_images (Create items and upload their photos); start_generation (Start 3D generation (spends the account''s credits)); confirm_scale (Confirm or correct re'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/pixeloa-ai-openapi.json
  type: http
slug: pixeloa-ai-authentication
source_filename: pixeloa-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/pixeloa-ai-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: pxk_live_…\n  description: 'Create keys in the dashboard under Account → API keys. Send as `Authorization:\n    Bearer pxk_live_…`. Scopes: read_catalog (Read items, catalogs and their public links);\n    write_catalog (Create catalogs; add, remove and reorder catalog items); upload_images (Create\n    items and upload their photos); start_generation (Start 3D generation (spends the account''s\n    credits)); confirm_scale (Confirm or correct re'\n  sources:\n  - openapi/pixeloa-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/pixeloa-ai/authentication/pixeloa-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- Augmented Reality
- E-Commerce
- 3D
---
