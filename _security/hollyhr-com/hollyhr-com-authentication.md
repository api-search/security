---
anonymous_access: false
api_key_in: []
api_specs:
- filename: hollyhr-com-org-units-api-openapi.yml
  format: yaml
  label: HollyHR Org Units API
  slug: hollyhr-com-org-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hollyhr-com/openapi/hollyhr-com-org-units-api-openapi.yml
- filename: hollyhr-com-people-api-openapi.yml
  format: yaml
  label: HollyHR People API
  slug: hollyhr-com-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hollyhr-com/openapi/hollyhr-com-people-api-openapi.yml
- filename: hollyhr-com-time-off-api-openapi.yml
  format: yaml
  label: HollyHR Time Off API
  slug: hollyhr-com-time-off-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hollyhr-com/openapi/hollyhr-com-time-off-api-openapi.yml
- filename: hollyhr-com-webhooks-api-openapi.yml
  format: yaml
  label: HollyHR Webhooks API
  slug: hollyhr-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hollyhr-com/openapi/hollyhr-com-webhooks-api-openapi.yml
- filename: hollyhr-com-working-patterns-api-openapi.yml
  format: yaml
  label: HollyHR Working Patterns API
  slug: hollyhr-com-working-patterns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hollyhr-com/openapi/hollyhr-com-working-patterns-api-openapi.yml
- filename: hollyhr-com-custom-fields-api-openapi.yml
  format: yaml
  label: HollyHR Custom Fields API
  slug: hollyhr-com-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hollyhr-com/openapi/hollyhr-com-custom-fields-api-openapi.yml
- filename: hollyhr-com-documents-api-openapi.yml
  format: yaml
  label: HollyHR Documents API
  slug: hollyhr-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hollyhr-com/openapi/hollyhr-com-documents-api-openapi.yml
- filename: hollyhr-com-employers-api-openapi.yml
  format: yaml
  label: HollyHR Employers API
  slug: hollyhr-com-employers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hollyhr-com/openapi/hollyhr-com-employers-api-openapi.yml
- filename: hollyhr-com-exports-api-openapi.yml
  format: yaml
  label: HollyHR Exports API
  slug: hollyhr-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hollyhr-com/openapi/hollyhr-com-exports-api-openapi.yml
- filename: hollyhr-com-integrations-api-openapi.yml
  format: yaml
  label: HollyHR Integrations API
  slug: hollyhr-com-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hollyhr-com/openapi/hollyhr-com-integrations-api-openapi.yml
- filename: hollyhr-com-meta-api-openapi.yml
  format: yaml
  label: HollyHR Meta API
  slug: hollyhr-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hollyhr-com/openapi/hollyhr-com-meta-api-openapi.yml
- filename: hollyhr-com-organisation-api-openapi.yml
  format: yaml
  label: HollyHR Organisation API
  slug: hollyhr-com-organisation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hollyhr-com/openapi/hollyhr-com-organisation-api-openapi.yml
- filename: hollyhr-com-provider-mappings-api-openapi.yml
  format: yaml
  label: HollyHR Provider Mappings API
  slug: hollyhr-com-provider-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hollyhr-com/openapi/hollyhr-com-provider-mappings-api-openapi.yml
- filename: hollyhr-com-reference-data-api-openapi.yml
  format: yaml
  label: HollyHR Reference Data API
  slug: hollyhr-com-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hollyhr-com/openapi/hollyhr-com-reference-data-api-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: HollyHR Authentication
name_suffix: Authentication
oauth_flows: []
overview: HollyHR declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: HollyHR
provider_slug: hollyhr-com
scheme_count: 1
schemes:
- evidence: Public API requests use scoped bearer tokens created by a System Admin in HollyHR.
  header: Authorization
  how_to_obtain: A System Admin creates an API key in Settings > Developers > API keys and copies the token shown once.
  location: header
  name: Bearer token
  scopes:
  - organisation:read
  - people:read
  - custom_fields:read
  - custom_fields:write
  - mcp:write
  - webhooks:manage
  - self:read
  - self:write
  type: http-bearer
slug: hollyhr-com-authentication
source_filename: hollyhr-com-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.hollyhr.com/authentication.md
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.hollyhr.com/authentication.md\nsources:\n- https://developers.hollyhr.com/authentication.md\n- https://developers.hollyhr.com/reference/webhooks\n- https://developers.hollyhr.com/quickstart.md\n- https://developers.hollyhr.com/reference/people\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: Public API requests use scoped bearer tokens created by a System Admin in HollyHR.\n  location: header\n  header: Authorization\n  scopes:\n  - organisation:read\n  - people:read\n  - custom_fields:read\n  - custom_fields:write\n  - mcp:write\n  - webhooks:manage\n  - self:read\n  - self:write\n  how_to_obtain: A System Admin creates an API key in Settings > Developers > API keys and copies the token shown once.\ndocs: https://developers.hollyhr.com/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/hollyhr-com/authentication/hollyhr-com-authentication.yml
summary_line: 1 scheme
tags:
- Human Resources
- Software-as-a-Service
- United Kingdom
- Small Business
- Payroll
---
