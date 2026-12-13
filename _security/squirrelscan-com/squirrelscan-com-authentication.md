---
anonymous_access: false
api_key_in: []
api_specs:
- filename: squirrelscan-com-audits-api-openapi.yml
  format: yaml
  label: squirrelscan Audits API
  slug: squirrelscan-com-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squirrelscan-com/openapi/squirrelscan-com-audits-api-openapi.yml
- filename: squirrelscan-com-credits-api-openapi.yml
  format: yaml
  label: squirrelscan Credits API
  slug: squirrelscan-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squirrelscan-com/openapi/squirrelscan-com-credits-api-openapi.yml
- filename: squirrelscan-com-organizations-api-openapi.yml
  format: yaml
  label: squirrelscan Organizations API
  slug: squirrelscan-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squirrelscan-com/openapi/squirrelscan-com-organizations-api-openapi.yml
- filename: squirrelscan-com-reports-api-openapi.yml
  format: yaml
  label: squirrelscan Reports API
  slug: squirrelscan-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squirrelscan-com/openapi/squirrelscan-com-reports-api-openapi.yml
- filename: squirrelscan-com-rules-api-openapi.yml
  format: yaml
  label: squirrelscan Rules API
  slug: squirrelscan-com-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squirrelscan-com/openapi/squirrelscan-com-rules-api-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: squirrelscan Authentication
name_suffix: Authentication
oauth_flows: []
overview: squirrelscan declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: squirrelscan
provider_slug: squirrelscan-com
scheme_count: 1
schemes:
- evidence: Every cloud call, including the REST API , publishing reports, browser rendering, and the hosted MCP server , authenticates with a single bearer token in the Authorization header.
  header: Authorization
  location: header
  name: Bearer token
  type: http-bearer
slug: squirrelscan-com-authentication
source_filename: squirrelscan-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.squirrelscan.com/developers/authentication
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.squirrelscan.com/developers/authentication\nsources:\n- https://docs.squirrelscan.com/developers/authentication\n- https://docs.squirrelscan.com/quickstart\n- https://docs.squirrelscan.com/developers/agents/claude-code\n- https://docs.squirrelscan.com/developers/agents/codex\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: Every cloud call, including the REST API , publishing reports, browser rendering, and the hosted MCP server , authenticates with a\n    single bearer token in the Authorization header.\n  location: header\n  header: Authorization\nnote: No OAuth flows or other schemes are documented on the provided pages.\ndocs: https://docs.squirrelscan.com/developers/authentication\n"
source_yaml_url: https://artifacts.apis.io/squirrelscan-com/authentication/squirrelscan-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- QA
- SEO
- Performance
- Security
- Accessibility
---
