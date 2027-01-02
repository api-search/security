---
anonymous_access: false
api_key_in: []
api_specs:
- filename: malibou-absences-api-openapi.yml
  format: yaml
  label: malibou Absences API
  slug: malibou-absences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/malibou/openapi/malibou-absences-api-openapi.yml
- filename: malibou-collaborators-api-openapi.yml
  format: yaml
  label: malibou Collaborators API
  slug: malibou-collaborators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/malibou/openapi/malibou-collaborators-api-openapi.yml
- filename: malibou-contracts-api-openapi.yml
  format: yaml
  label: malibou Contracts API
  slug: malibou-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/malibou/openapi/malibou-contracts-api-openapi.yml
- filename: malibou-reports-api-openapi.yml
  format: yaml
  label: malibou Reports API
  slug: malibou-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/malibou/openapi/malibou-reports-api-openapi.yml
- filename: malibou-work-locations-api-openapi.yml
  format: yaml
  label: malibou Work Locations API
  slug: malibou-work-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/malibou/openapi/malibou-work-locations-api-openapi.yml
auth_types: []
description: Authentication for the malibou public API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: malibou Authentication
name_suffix: Authentication
oauth_flows: []
overview: malibou declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: malibou
provider_slug: malibou
scheme_count: 1
schemes:
- evidence: The malibou public API authenticates requests with an **API key**. You create a key from the malibou app, then send it as a **Bearer token** on every request.
  header: Authorization
  how_to_obtain: Create an API key in the malibou app under Profile → My company → API keys and copy the secret.
  location: header
  name: Bearer token
  type: apiKey
slug: malibou-authentication
source_filename: malibou-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.malibou.com/authentication.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.malibou.com/authentication.md\nsources:\n- https://developers.malibou.com/authentication.md\n- https://developers.malibou.com/quickstart.md\ndescription: Authentication for the malibou public API\nschemes:\n- type: apiKey\n  name: Bearer token\n  evidence: The malibou public API authenticates requests with an **API key**. You create a key from the malibou app, then send it as a **Bearer\n    token** on every request.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the malibou app under Profile → My company → API keys and copy the secret.\nnote: All requests under /api/public/v1 require the Authorization header with the Bearer token.\ndocs: https://developers.malibou.com/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/malibou/authentication/malibou-authentication.yml
summary_line: 1 scheme
tags:
- Human Resources
- Payroll
- Software-as-a-Service
- French
- Company
---
