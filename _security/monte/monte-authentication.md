---
anonymous_access: false
api_key_in: []
api_specs:
- filename: monte-openapi-generated.yml
  format: yaml
  label: Monte API
  slug: monte-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monte/openapi/_ae-authored/monte-openapi-generated.yml
auth_types: []
description: Authentication for Monte API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Monte Authentication
name_suffix: Authentication
oauth_flows: []
overview: Monte declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Monte
provider_slug: monte
scheme_count: 1
schemes:
- evidence: 'curl "$MONTE_BASE_URL/v1/chat/completions" \ -H "Authorization: Bearer $MONTE_API_KEY" \ -H "Content-Type: application/json"'
  header: Authorization
  how_to_obtain: Create an API key with `monte key create --name <name> --deployment <deployment>`; the command prints the key once.
  location: header
  name: Monte API Key
  type: http-bearer
slug: monte-authentication
source_filename: monte-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.trymonte.ai/quickstart.md
source_yaml: "generated: '2026-12-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.trymonte.ai/quickstart.md\nsources:\n- https://docs.trymonte.ai/quickstart.md\n- https://docs.trymonte.ai/commands/setup.md\ndescription: Authentication for Monte API\nschemes:\n- type: http-bearer\n  name: Monte API Key\n  evidence: 'curl \"$MONTE_BASE_URL/v1/chat/completions\" \\ -H \"Authorization: Bearer $MONTE_API_KEY\" \\ -H \"Content-Type: application/json\"'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key with `monte key create --name <name> --deployment <deployment>`; the command prints the key once.\ndocs: https://docs.trymonte.ai/quickstart.md\n"
source_yaml_url: https://artifacts.apis.io/monte/authentication/monte-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Models
- Cloud
---
