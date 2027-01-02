---
anonymous_access: false
api_key_in: []
api_specs:
- filename: consus-inference-api-openapi.yml
  format: yaml
  label: Consus Inference API
  slug: consus-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/consus/openapi/consus-inference-api-openapi.yml
- filename: consus-management-api-openapi.yml
  format: yaml
  label: Consus Management API
  slug: consus-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/consus/openapi/consus-management-api-openapi.yml
- filename: consus-models-api-openapi.yml
  format: yaml
  label: Consus Models API
  slug: consus-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/consus/openapi/consus-models-api-openapi.yml
- filename: consus-system-api-openapi.yml
  format: yaml
  label: Consus System API
  slug: consus-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/consus/openapi/consus-system-api-openapi.yml
auth_types: []
description: Authentication methods for Consus Gateway
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Consus Authentication
name_suffix: Authentication
oauth_flows: []
overview: Consus declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Consus
provider_slug: consus
scheme_count: 2
schemes:
- evidence: 'Include your key in the `x-api-key` header:'
  header: x-api-key
  how_to_obtain: Obtain an API key via the Consus portal or Management API.
  location: header
  name: x-api-key
  type: apiKey
- evidence: '`x-api-key` is the default and recommended header. For clients that can''t set custom headers, Consus Gateway also accepts your key as a standard Bearer token:'
  header: Authorization
  how_to_obtain: Use the same Consus API key as a Bearer token in the Authorization header.
  location: header
  name: Authorization
  type: http-bearer
slug: consus-authentication
source_filename: consus-authentication.yml
source_heading: Authentication Profile
source_url: https://gateway.consus.io/authentication.md
source_yaml: "generated: '2026-12-15'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://gateway.consus.io/authentication.md\nsources:\n- https://gateway.consus.io/authentication.md\n- https://gateway.consus.io/getting-started.md\ndescription: Authentication methods for Consus Gateway\nschemes:\n- type: apiKey\n  name: x-api-key\n  evidence: 'Include your key in the `x-api-key` header:'\n  location: header\n  header: x-api-key\n  how_to_obtain: Obtain an API key via the Consus portal or Management API.\n- type: http-bearer\n  name: Authorization\n  evidence: '`x-api-key` is the default and recommended header. For clients that can''t set custom headers, Consus Gateway also accepts your key\n    as a standard Bearer token:'\n  location: header\n  header: Authorization\n  how_to_obtain: Use the same Consus API key as a Bearer token in the Authorization header.\ndocs: https://gateway.consus.io/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/consus/authentication/consus-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Security
- Government
- Compliance
- Defense
---
