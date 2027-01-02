---
anonymous_access: false
api_key_in: []
api_specs:
- filename: captain-openapi-generated.yml
  format: yaml
  label: Captain API
  slug: captain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captain/openapi/_ae-authored/captain-openapi-generated.yml
auth_types: []
description: Authentication schemes published on the referenced Captain documentation pages.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Captain Authentication
name_suffix: Authentication
oauth_flows: []
overview: Captain declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Captain
provider_slug: captain
scheme_count: 1
schemes:
- evidence: 'headers={"Authorization": f"Bearer {API_KEY}"}'
  header: Authorization
  location: header
  name: API Key
  type: http-bearer
slug: captain-authentication
source_filename: captain-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.captain.dev/changelog/2026-12-12-api-key-scopes.md
source_yaml: "generated: '2026-12-13'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.captain.dev/changelog/2026-12-12-api-key-scopes.md\nsources:\n- https://docs.captain.dev/changelog/2026-12-12-api-key-scopes.md\n- https://docs.captain.dev/reference/webhooks/endpoints/rotate-secret.md\n- https://docs.captain.dev/changelog/2026-08-08-s3-access-key-auth-for-syncs.md\n- https://docs.captain.dev/changelog/2026-04-27-iam-role-auth-for-s3.md\ndescription: Authentication schemes published on the referenced Captain documentation pages.\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'headers={\"Authorization\": f\"Bearer {API_KEY}\"}'\n  location: header\n  header: Authorization\ndocs: https://docs.captain.dev/changelog/2026-12-12-api-key-scopes.md\n"
source_yaml_url: https://artifacts.apis.io/captain/authentication/captain-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- File-Search
- Cloud Storage
- Multi-Modal
---
