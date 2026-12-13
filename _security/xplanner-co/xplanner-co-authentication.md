---
anonymous_access: false
api_key_in: []
api_specs:
- filename: xplanner-co-openapi-generated.yml
  format: yaml
  label: XPlanner API
  slug: xplanner-co-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xplanner-co/openapi/_ae-authored/xplanner-co-openapi-generated.yml
auth_types: []
description: Authentication schemes for XPlanner API v1
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: XPlanner Authentication
name_suffix: Authentication
oauth_flows: []
overview: XPlanner declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: XPlanner
provider_slug: xplanner-co
scheme_count: 1
schemes:
- evidence: All v1 endpoints work with the Bearer API key in the Authorization header.
  header: Authorization
  how_to_obtain: Generate an API key in Account > API keys and use the value prefixed with "Bearer " in the Authorization header.
  location: header
  name: Bearer API key
  type: http-bearer
slug: xplanner-co-authentication
source_filename: xplanner-co-authentication.yml
source_heading: Authentication Profile
source_url: https://xplanner.co/en/docs/api/v1/authentication
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://xplanner.co/en/docs/api/v1/authentication\nsources:\n- https://xplanner.co/en/docs/api/v1/authentication\n- https://xplanner.co/en/docs/app/getting-started\n- https://xplanner.co/en/docs/api/v1/quick-start\n- https://xplanner.co/en/docs/app/mcp\ndescription: Authentication schemes for XPlanner API v1\nschemes:\n- type: http-bearer\n  name: Bearer API key\n  evidence: All v1 endpoints work with the Bearer API key in the Authorization header.\n  location: header\n  header: Authorization\n  how_to_obtain: Generate an API key in Account > API keys and use the value prefixed with \"Bearer \" in the Authorization header.\nnote: No OAuth2 flows, API key, or other authentication methods are documented on the provided pages.\ndocs: https://xplanner.co/en/docs/api/v1/authentication\n"
source_yaml_url: https://artifacts.apis.io/xplanner-co/authentication/xplanner-co-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Social Media
- Content Planning
- Automation
- Collaboration
---
