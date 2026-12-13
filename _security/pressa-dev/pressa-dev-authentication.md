---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pressa-dev-account-api-openapi.yml
  format: yaml
  label: Pressa Account API
  slug: pressa-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressa-dev/openapi/pressa-dev-account-api-openapi.yml
- filename: pressa-dev-compile-api-openapi.yml
  format: yaml
  label: Pressa Compile API
  slug: pressa-dev-compile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressa-dev/openapi/pressa-dev-compile-api-openapi.yml
- filename: pressa-dev-mcp-api-openapi.yml
  format: yaml
  label: Pressa MCP API
  slug: pressa-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressa-dev/openapi/pressa-dev-mcp-api-openapi.yml
- filename: pressa-dev-public-templates-api-openapi.yml
  format: yaml
  label: Pressa public templates API
  slug: pressa-dev-public-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressa-dev/openapi/pressa-dev-public-templates-api-openapi.yml
- filename: pressa-dev-render-api-openapi.yml
  format: yaml
  label: Pressa Render API
  slug: pressa-dev-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressa-dev/openapi/pressa-dev-render-api-openapi.yml
- filename: pressa-dev-templates-api-openapi.yml
  format: yaml
  label: Pressa Templates API
  slug: pressa-dev-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressa-dev/openapi/pressa-dev-templates-api-openapi.yml
auth_types: []
description: 'Pressa uses a bearer token passed in the Authorization header. A key can be generated in the user dashboard and is sent as `Authorization: Bearer <key>`.'
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Pressa Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pressa declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Pressa
provider_slug: pressa-dev
scheme_count: 1
schemes:
- evidence: 'Generate a key in your dashboard (keys start with pressa_ ) and send it as an Authorization: Bearer pressa_xxx header.'
  header: Authorization
  how_to_obtain: Generate a key in your dashboard
  location: header
  name: Pressa API Key
  type: http-bearer
slug: pressa-dev-authentication
source_filename: pressa-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://pressa.dev/setup.md
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://pressa.dev/setup.md\nsources:\n- https://pressa.dev/setup.md\n- https://pressa.dev/docs\ndescription: 'Pressa uses a bearer token passed in the Authorization header. A key can be generated in the user dashboard and is sent as `Authorization:\n  Bearer <key>`.'\nschemes:\n- type: http-bearer\n  name: Pressa API Key\n  evidence: 'Generate a key in your dashboard (keys start with pressa_ ) and send it as an Authorization: Bearer pressa_xxx header.'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a key in your dashboard\nnote: No OAuth flows or other authentication methods are documented on the pages.\ndocs: https://pressa.dev/setup.md\n"
source_yaml_url: https://artifacts.apis.io/pressa-dev/authentication/pressa-dev-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Document Generation
- LaTeX
- PDF
- Software-as-a-Service
- Company
---
