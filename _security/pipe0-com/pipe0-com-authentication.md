---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pipe0-com-openapi-openapi.json
  format: json
  label: Pipe0 API Openapi API
  slug: pipe0-api-openapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipe0-com/openapi/_original/pipe0-com-openapi-openapi.json
auth_types: []
description: Authentication schemes for pipe0 as documented.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: pipe0 Authentication
name_suffix: Authentication
oauth_flows: []
overview: pipe0 declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: pipe0
provider_slug: pipe0-com
scheme_count: 1
schemes:
- evidence: Every request to pipe0 needs an API key, sent as a bearer token.
  header: Authorization
  how_to_obtain: Create an API key in the pipe0 dashboard (Log in, select "API and MCP" in the sidebar, then create a new key).
  location: header
  name: Bearer
  type: http-bearer
slug: pipe0-com-authentication
source_filename: pipe0-com-authentication.yml
source_heading: Authentication Profile
source_url: https://pipe0.com/docs/authentication
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://pipe0.com/docs/authentication\nsources:\n- https://pipe0.com/docs/authentication\n- https://pipe0.com/docs/connections\n- https://pipe0.com/blog/our-experience-using-better-auth.md\n- https://pipe0.com/docs\ndescription: Authentication schemes for pipe0 as documented.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Every request to pipe0 needs an API key, sent as a bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the pipe0 dashboard (Log in, select \"API and MCP\" in the sidebar, then create a new key).\ndocs: https://pipe0.com/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/pipe0-com/authentication/pipe0-com-authentication.yml
summary_line: 1 scheme
tags:
- GTM Automation
- Data Enrichment
- MCP Server
- AI Platform
- Lead Routing
---
