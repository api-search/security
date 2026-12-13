---
anonymous_access: false
api_key_in: []
api_specs:
- filename: svglab-app-generate-api-openapi.yml
  format: yaml
  label: SVG Lab Generate API
  slug: svglab-app-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svglab-app/openapi/svglab-app-generate-api-openapi.yml
- filename: svglab-app-guides-api-openapi.yml
  format: yaml
  label: SVG Lab Guides API
  slug: svglab-app-guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svglab-app/openapi/svglab-app-guides-api-openapi.yml
- filename: svglab-app-jobs-api-openapi.yml
  format: yaml
  label: SVG Lab Jobs API
  slug: svglab-app-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svglab-app/openapi/svglab-app-jobs-api-openapi.yml
- filename: svglab-app-ops-api-openapi.yml
  format: yaml
  label: SVG Lab Ops API
  slug: svglab-app-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svglab-app/openapi/svglab-app-ops-api-openapi.yml
- filename: svglab-app-projects-api-openapi.yml
  format: yaml
  label: SVG Lab Projects API
  slug: svglab-app-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svglab-app/openapi/svglab-app-projects-api-openapi.yml
- filename: svglab-app-tools-api-openapi.yml
  format: yaml
  label: SVG Lab Tools API
  slug: svglab-app-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svglab-app/openapi/svglab-app-tools-api-openapi.yml
- filename: svglab-app-uploads-api-openapi.yml
  format: yaml
  label: SVG Lab Uploads API
  slug: svglab-app-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svglab-app/openapi/svglab-app-uploads-api-openapi.yml
- filename: svglab-app-usage-api-openapi.yml
  format: yaml
  label: SVG Lab Usage API
  slug: svglab-app-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svglab-app/openapi/svglab-app-usage-api-openapi.yml
auth_types: []
description: Authentication methods for SVG Lab MCP
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SVG Lab Authentication
name_suffix: Authentication
oauth_flows: []
overview: SVG Lab declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SVG Lab
provider_slug: svglab-app
scheme_count: 1
schemes:
- evidence: 'Sign-in OAuth: your app opens SVG Lab, you press Approve'
  flows:
  - authorization_code
  name: OAuth Sign‑in
  type: oauth2
slug: svglab-app-authentication
source_filename: svglab-app-authentication.yml
source_heading: Authentication Profile
source_url: https://svglab.app/mcp-setup
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://svglab.app/mcp-setup\nsources:\n- https://svglab.app/mcp-setup\ndescription: Authentication methods for SVG Lab MCP\nschemes:\n- type: oauth2\n  name: OAuth Sign‑in\n  evidence: 'Sign-in OAuth: your app opens SVG Lab, you press Approve'\n  flows:\n  - authorization_code\ndocs: https://svglab.app/mcp-setup\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/svglab-app/authentication/svglab-app-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Design
- SVG
- Editor
- Free
---
