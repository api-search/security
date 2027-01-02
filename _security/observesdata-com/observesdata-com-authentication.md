---
anonymous_access: false
api_key_in: []
api_specs:
- filename: observesdata-com-openapi-generated.yml
  format: yaml
  label: ObservesData API
  slug: observesdata-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/observesdata-com/openapi/_ae-authored/observesdata-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ObservesData Authentication
name_suffix: Authentication
oauth_flows: []
overview: ObservesData declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ObservesData
provider_slug: observesdata-com
scheme_count: 1
schemes:
- evidence: Send the key as a bearer token.
  header: Authorization
  location: header
  name: Bearer
  type: http-bearer
slug: observesdata-com-authentication
source_filename: observesdata-com-authentication.yml
source_heading: Authentication Profile
source_url: https://observesdata.com/guides/email-authentication/
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://observesdata.com/guides/email-authentication/\nsources:\n- https://observesdata.com/guides/email-authentication/\n- https://observesdata.com/guides/email-authentication/mta-sts\n- https://observesdata.com/guides/domain-api/sandbox-quickstart\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Send the key as a bearer token.\n  location: header\n  header: Authorization\ndocs: https://observesdata.com/guides/email-authentication/\n"
source_yaml_url: https://artifacts.apis.io/observesdata-com/authentication/observesdata-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Data
- Sandbox
- Observability
---
