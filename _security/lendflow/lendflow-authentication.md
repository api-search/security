---
anonymous_access: false
api_key_in: []
api_specs:
- filename: lendflow-openapi-generated.yml
  format: yaml
  label: Lendflow API
  slug: lendflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendflow/openapi/_ae-authored/lendflow-openapi-generated.yml
auth_types: []
description: Authentication schemes for Lendflow API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Lendflow Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lendflow declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Lendflow
provider_slug: lendflow
scheme_count: 1
schemes:
- evidence: Lendflow uses bearer token authentication for API requests.
  header: Authorization
  how_to_obtain: Integration Tokens are created via the Integration Tokens page; Login Bearer Tokens are obtained via the Get Bearer Token endpoint.
  location: header
  name: Bearer Token
  type: http-bearer
slug: lendflow-authentication
source_filename: lendflow-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.lendflow.com/lendflow-external/docs/authentication-overview.md
source_yaml: "generated: '2026-12-05'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.lendflow.com/lendflow-external/docs/authentication-overview.md\nsources:\n- https://docs.lendflow.com/lendflow-external/docs/authentication-overview.md\n- https://docs.lendflow.com/api-reference/authentication/get-bearer-token.md\n- https://docs.lendflow.com/api-reference/authentication/refresh-access-token.md\n- https://docs.lendflow.com/api-reference/authentication/get-current-user.md\ndescription: Authentication schemes for Lendflow API\nschemes:\n- type: http-bearer\n  name: Bearer Token\n  evidence: Lendflow uses bearer token authentication for API requests.\n  location: header\n  header: Authorization\n  how_to_obtain: Integration Tokens are created via the Integration Tokens page; Login Bearer Tokens are obtained via the Get Bearer Token endpoint.\ndocs: https://docs.lendflow.com/lendflow-external/docs/authentication-overview.md\n"
source_yaml_url: https://artifacts.apis.io/lendflow/authentication/lendflow-authentication.yml
summary_line: 1 scheme
tags:
- Fintech
- Embedded Credit
- Lending Platform
- Software-as-a-Service
- Financial Services
---
