---
anonymous_access: false
api_key_in: []
api_specs:
- filename: xitoring-com-core-openapi-generated.yml
  format: yaml
  label: Xitoring core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xitoring-com/openapi/_ae-authored/xitoring-com-core-openapi-generated.yml
- filename: xitoring-com-incidents-openapi-generated.yml
  format: yaml
  label: Xitoring Incidents API
  slug: incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xitoring-com/openapi/_ae-authored/xitoring-com-incidents-openapi-generated.yml
- filename: xitoring-com-on-call-openapi-generated.yml
  format: yaml
  label: Xitoring On-Call API
  slug: on-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xitoring-com/openapi/_ae-authored/xitoring-com-on-call-openapi-generated.yml
auth_types: []
description: Authentication methods as published on Xitoring documentation pages.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Xitoring Authentication
name_suffix: Authentication
oauth_flows: []
overview: Xitoring declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Xitoring
provider_slug: xitoring-com
scheme_count: 1
schemes:
- evidence: 'Authentication: Bearer token (Xitoring API key)'
  header: Authorization
  how_to_obtain: Generate an API key in Dashboard → Account → API Access → Generate Key
  location: header
  name: Bearer token
  type: http-bearer
slug: xitoring-com-authentication
source_filename: xitoring-com-authentication.yml
source_heading: Authentication Profile
source_url: https://xitoring.com/docs/getting-started/
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://xitoring.com/docs/getting-started/\nsources:\n- https://xitoring.com/docs/getting-started/\n- https://xitoring.com/docs/mcp/\ndescription: Authentication methods as published on Xitoring documentation pages.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'Authentication: Bearer token (Xitoring API key)'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate an API key in Dashboard → Account → API Access → Generate Key\ndocs: https://xitoring.com/docs/getting-started/\n"
source_yaml_url: https://artifacts.apis.io/xitoring-com/authentication/xitoring-com-authentication.yml
summary_line: 1 scheme
tags:
- Monitoring
- DevOps
- Software-as-a-Service
- Infrastructure
- Uptime
- Company
---
