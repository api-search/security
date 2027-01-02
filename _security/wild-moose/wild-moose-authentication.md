---
anonymous_access: false
api_key_in: []
api_specs:
- filename: wild-moose-playbook-execution-api-openapi.yml
  format: yaml
  label: Wild Moose Playbook Execution API
  slug: wild-moose-playbook-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wild-moose/openapi/wild-moose-playbook-execution-api-openapi.yml
auth_types: []
description: Authentication schemes for Wild Moose API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Wild Moose Authentication
name_suffix: Authentication
oauth_flows: []
overview: Wild Moose declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Wild Moose
provider_slug: wild-moose
scheme_count: 1
schemes:
- evidence: All API requests must include a valid JWT token in the `Authorization` header.
  header: Authorization
  location: header
  name: Bearer
  type: http-bearer
slug: wild-moose-authentication
source_filename: wild-moose-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.wildmoose.ai/api-reference/authentication.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.wildmoose.ai/api-reference/authentication.md\nsources:\n- https://docs.wildmoose.ai/api-reference/authentication.md\n- https://docs.wildmoose.ai/quickstart.md\ndescription: Authentication schemes for Wild Moose API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: All API requests must include a valid JWT token in the `Authorization` header.\n  location: header\n  header: Authorization\ndocs: https://docs.wildmoose.ai/api-reference/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/wild-moose/authentication/wild-moose-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI SRE
- Incident Response
- Observability
- Root Cause Analysis
- DevOps
- Artificial Intelligence
- Alerting
---
