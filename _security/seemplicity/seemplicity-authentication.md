---
anonymous_access: false
api_key_in: []
api_specs:
- filename: seemplicity-openapi-generated.yml
  format: yaml
  label: Seemplicity API
  slug: seemplicity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seemplicity/openapi/_ae-authored/seemplicity-openapi-generated.yml
auth_types: []
description: Bearer JWT token passed in the Authorization header
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Seemplicity Authentication
name_suffix: Authentication
oauth_flows: []
overview: Seemplicity declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Seemplicity
provider_slug: seemplicity
scheme_count: 1
schemes:
- evidence: 'Authorization: Bearer <JWT>'
  header: Authorization
  how_to_obtain: Generate an API token in Settings > Authentication - API Tokens, then generate a JWT from that token as described in the quickstart guide.
  location: header
  name: Bearer
  type: http-bearer
slug: seemplicity-authentication
source_filename: seemplicity-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.seemplicity.io/quickstart.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.seemplicity.io/quickstart.md\nsources:\n- https://developers.seemplicity.io/quickstart.md\ndescription: Bearer JWT token passed in the Authorization header\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Authorization: Bearer <JWT>'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate an API token in Settings > Authentication - API Tokens, then generate a JWT from that token as described in the quickstart\n    guide.\ndocs: https://developers.seemplicity.io/quickstart.md\n"
source_yaml_url: https://artifacts.apis.io/seemplicity/authentication/seemplicity-authentication.yml
summary_line: 1 scheme
tags:
- Security
- Artificial Intelligence
- Exposure Management
- Software-as-a-Service
- Automation
- Company
---
