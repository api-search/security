---
anonymous_access: false
api_key_in: []
api_specs:
- filename: resolvemesh-com-billing-api-openapi.yml
  format: yaml
  label: ResolveMesh Billing API
  slug: resolvemesh-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvemesh-com/openapi/resolvemesh-com-billing-api-openapi.yml
- filename: resolvemesh-com-compatibility-intelligence-api-openapi.yml
  format: yaml
  label: ResolveMesh Compatibility intelligence API
  slug: resolvemesh-com-compatibility-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvemesh-com/openapi/resolvemesh-com-compatibility-intelligence-api-openapi.yml
- filename: resolvemesh-com-demand-intelligence-api-openapi.yml
  format: yaml
  label: ResolveMesh Demand intelligence API
  slug: resolvemesh-com-demand-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvemesh-com/openapi/resolvemesh-com-demand-intelligence-api-openapi.yml
- filename: resolvemesh-com-operations-api-openapi.yml
  format: yaml
  label: ResolveMesh Operations API
  slug: resolvemesh-com-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvemesh-com/openapi/resolvemesh-com-operations-api-openapi.yml
- filename: resolvemesh-com-resolution-api-openapi.yml
  format: yaml
  label: ResolveMesh Resolution API
  slug: resolvemesh-com-resolution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvemesh-com/openapi/resolvemesh-com-resolution-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: ResolveMesh Authentication
name_suffix: Authentication
oauth_flows: []
overview: ResolveMesh secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ResolveMesh
provider_slug: resolvemesh-com
scheme_count: 1
schemes:
- bearerFormat: ResolveMesh API key
  description: Use a tenant-scoped rsl_live_ or rsl_test_ API key.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/resolvemesh-com-openapi.json
  type: http
slug: resolvemesh-com-authentication
source_filename: resolvemesh-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/resolvemesh-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: ResolveMesh API key\n  description: Use a tenant-scoped rsl_live_ or rsl_test_ API key.\n  sources:\n  - openapi/resolvemesh-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/resolvemesh-com/authentication/resolvemesh-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Capability Routing
- Integration
- Compatibility
- Open Source
---
