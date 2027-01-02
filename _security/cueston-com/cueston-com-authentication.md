---
anonymous_access: false
api_key_in: []
api_specs:
- filename: cueston-com-api-openapi-generated.yml
  format: yaml
  label: Cueston REST API
  slug: api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cueston-com/openapi/_ae-authored/cueston-com-api-openapi-generated.yml
- filename: cueston-com-core-openapi-generated.yml
  format: yaml
  label: Cueston core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cueston-com/openapi/_ae-authored/cueston-com-core-openapi-generated.yml
- filename: cueston-com-webhooks-openapi-generated.yml
  format: yaml
  label: Cueston Webhooks API
  slug: webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cueston-com/openapi/_ae-authored/cueston-com-webhooks-openapi-generated.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Cueston Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cueston declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Cueston
provider_slug: cueston-com
scheme_count: 1
schemes:
- evidence: For automation, or an app that can't sign in, send a secret API key (sk_) to the Cueston MCP server instead.
  header: Authorization
  how_to_obtain: Create a secret API key (starts with sk_) in Settings → Integrations → AI agents or Settings → API keys.
  location: header
  name: Bearer
  type: http-bearer
slug: cueston-com-authentication
source_filename: cueston-com-authentication.yml
source_heading: Authentication Profile
source_url: https://cueston.com/docs/mcp/api-keys
source_yaml: "generated: '2026-12-12'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://cueston.com/docs/mcp/api-keys\nsources:\n- https://cueston.com/docs/mcp/api-keys\n- https://cueston.com/tools/onboarding-grader\n- https://cueston.com/switch\n- https://cueston.com/product/checklists\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: For automation, or an app that can't sign in, send a secret API key (sk_) to the Cueston MCP server instead.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a secret API key (starts with sk_) in Settings → Integrations → AI agents or Settings → API keys.\ndocs: https://cueston.com/docs/mcp/api-keys\n"
source_yaml_url: https://artifacts.apis.io/cueston-com/authentication/cueston-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Software-as-a-Service
- Demo
- Onboarding
---
