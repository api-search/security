---
anonymous_access: false
api_key_in: []
api_specs:
- filename: savanto-ai-api-openapi.json
  format: json
  label: Savanto API API
  slug: savanto-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/savanto-ai/openapi/_original/savanto-ai-api-openapi.json
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Savanto Authentication
name_suffix: Authentication
oauth_flows: []
overview: Savanto declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Savanto
provider_slug: savanto-ai
scheme_count: 1
schemes:
- evidence: All Savanto API requests require a Bearer token in the Authorization header.
  header: Authorization
  location: header
  name: Bearer
  type: http-bearer
slug: savanto-ai-authentication
source_filename: savanto-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://savanto.ai/docs/dashboard/api-keys
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://savanto.ai/docs/dashboard/api-keys\nsources:\n- https://savanto.ai/docs/dashboard/api-keys\n- https://savanto.ai/docs/developers/authentication\n- https://savanto.ai/docs/getting-started/introduction\n- https://savanto.ai/docs/getting-started/quick-start\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: All Savanto API requests require a Bearer token in the Authorization header.\n  location: header\n  header: Authorization\ndocs: https://savanto.ai/docs/dashboard/api-keys\n"
source_yaml_url: https://artifacts.apis.io/savanto-ai/authentication/savanto-ai-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Engineering
- Enterprise
- Automation
- Software-as-a-Service
---
