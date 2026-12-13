---
anonymous_access: false
api_key_in: []
api_specs:
- filename: zihin-ai-openapi-generated.yml
  format: yaml
  label: Zihin.ai API
  slug: zihin-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zihin-ai/openapi/_ae-authored/zihin-ai-openapi-generated.yml
auth_types: []
description: Authentication methods supported by Zihin API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Zihin.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zihin.ai declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Zihin.ai
provider_slug: zihin-ai
scheme_count: 2
schemes:
- evidence: Use API Key authentication for public endpoints and simple server-to-server integrations.
  header: X-Api-Key
  how_to_obtain: Create a new API Key in the console (Settings > API Keys).
  location: header
  name: API Key
  type: apiKey
- evidence: Use JWT authentication for multi-tenant applications that pass end-user context on each request.
  header: Authorization
  how_to_obtain: Obtain a JWT token from your identity provider and include it in the Authorization header.
  location: header
  name: JWT
  type: http-bearer
slug: zihin-ai-authentication
source_filename: zihin-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.zihin.ai/quickstart/authentication
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.zihin.ai/quickstart/authentication\nsources:\n- https://docs.zihin.ai/quickstart/authentication\n- https://docs.zihin.ai/platform-admin/api-keys\n- https://docs.zihin.ai/quickstart\n- https://docs.zihin.ai/quickstart/concepts\ndescription: Authentication methods supported by Zihin API\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Use API Key authentication for public endpoints and simple server-to-server integrations.\n  location: header\n  header: X-Api-Key\n  how_to_obtain: Create a new API Key in the console (Settings > API Keys).\n- type: http-bearer\n  name: JWT\n  evidence: Use JWT authentication for multi-tenant applications that pass end-user context on each request.\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain a JWT token from your identity provider and include it in the Authorization header.\nnote: 'Both methods also require\
  \ additional headers for JWT: x-tenant-id and x-agent-id.'\ndocs: https://docs.zihin.ai/quickstart/authentication\n"
source_yaml_url: https://artifacts.apis.io/zihin-ai/authentication/zihin-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Automation
- Enterprise
- Platform
---
