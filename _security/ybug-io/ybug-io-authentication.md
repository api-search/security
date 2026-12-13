---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ybug-io-openapi-generated.yml
  format: yaml
  label: Ybug API
  slug: ybug-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ybug-io/openapi/_ae-authored/ybug-io-openapi-generated.yml
auth_types: []
description: All requests to the Ybug API must be authenticated using a Bearer token sent in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Ybug Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ybug declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Ybug
provider_slug: ybug-io
scheme_count: 1
schemes:
- evidence: All requests to the Ybug API must be authenticated using a Bearer token sent in the Authorization header.
  header: Authorization
  how_to_obtain: Sign in to your Ybug Dashboard, open Profile settings → API, click Generate token and copy the value.
  location: header
  name: Bearer
  type: http-bearer
slug: ybug-io-authentication
source_filename: ybug-io-authentication.yml
source_heading: Authentication Profile
source_url: https://ybug.io/docs/api/authentication
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://ybug.io/docs/api/authentication\nsources:\n- https://ybug.io/docs/api/authentication\ndescription: All requests to the Ybug API must be authenticated using a Bearer token sent in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: All requests to the Ybug API must be authenticated using a Bearer token sent in the Authorization header.\n  location: header\n  header: Authorization\n  how_to_obtain: Sign in to your Ybug Dashboard, open Profile settings → API, click Generate token and copy the value.\nnote: No OAuth2 flows or other authentication schemes are documented.\ndocs: https://ybug.io/docs/api/authentication\n"
source_yaml_url: https://artifacts.apis.io/ybug-io/authentication/ybug-io-authentication.yml
summary_line: 1 scheme
tags:
- Visual Bug Reporting
- Feedback Tool
- Web Integration
- Software-as-a-Service
- Customer Service
---
