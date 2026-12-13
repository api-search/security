---
anonymous_access: false
api_key_in: []
api_specs:
- filename: topologyindex-com-public-api-openapi.yml
  format: yaml
  label: Topology Index Public API
  slug: topologyindex-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topologyindex-com/openapi/topologyindex-com-public-api-openapi.yml
- filename: topologyindex-com-tenant-api-openapi.yml
  format: yaml
  label: Topology Index Tenant API
  slug: topologyindex-com-tenant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topologyindex-com/openapi/topologyindex-com-tenant-api-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Topology Index Authentication
name_suffix: Authentication
oauth_flows: []
overview: Topology Index declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Topology Index
provider_slug: topologyindex-com
scheme_count: 1
schemes:
- evidence: 'Private routes take `Authorization: Bearer fmk_<credential_id>_<secret>`.'
  header: Authorization
  how_to_obtain: Credentials are provisioned by the operator.
  location: header
  name: Bearer
  scopes:
  - artifacts:read
  - formations:write
  - recommendations:read
  - evaluations:plan
  - evaluations:start
  - evaluations:read
  - evaluations:cancel
  - runs:report
  - adoptions:write
  - subscriptions:write
  - events:read
  - account:read
  type: http-bearer
slug: topologyindex-com-authentication
source_filename: topologyindex-com-authentication.yml
source_heading: Authentication Profile
source_url: https://topologyindex.com/docs/api/authentication.md
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://topologyindex.com/docs/api/authentication.md\nsources:\n- https://topologyindex.com/docs/api/authentication.md\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Private routes take `Authorization: Bearer fmk_<credential_id>_<secret>`.'\n  location: header\n  header: Authorization\n  scopes:\n  - artifacts:read\n  - formations:write\n  - recommendations:read\n  - evaluations:plan\n  - evaluations:start\n  - evaluations:read\n  - evaluations:cancel\n  - runs:report\n  - adoptions:write\n  - subscriptions:write\n  - events:read\n  - account:read\n  how_to_obtain: Credentials are provisioned by the operator.\ndocs: https://topologyindex.com/docs/api/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/topologyindex-com/authentication/topologyindex-com-authentication.yml
summary_line: 1 scheme
tags:
- AI Agents
- multi‑agent patterns
- Orchestration
- task domains
- starter formations
- API Service
---
