---
anonymous_access: false
api_key_in: []
api_specs:
- filename: solucortex-ai-openapi-generated.yml
  format: yaml
  label: SoluCortex API
  slug: solucortex-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solucortex-ai/openapi/_ae-authored/solucortex-ai-openapi-generated.yml
auth_types: []
description: Authentication schemes for SoluCortex API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SoluCortex Authentication
name_suffix: Authentication
oauth_flows: []
overview: SoluCortex declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SoluCortex
provider_slug: solucortex-ai
scheme_count: 2
schemes:
- evidence: The Admin Token has full access. Never expose it in client code or public repositories.
  header: X-Admin-Token
  how_to_obtain: Configured as an environment variable on the server; set X-Admin-Token header with the value of SOLUCORTEX_ADMIN_TOKEN.
  location: header
  name: Admin Token
  type: apiKey
- evidence: 'Authorization: Bearer scx_<api_key>'
  header: Authorization
  how_to_obtain: Generated automatically when a project is created; additional keys can be created via the UI (Project dashboard → New API Key) or via the Admin API.
  location: header
  name: Project API Key
  type: http-bearer
slug: solucortex-ai-authentication
source_filename: solucortex-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://solucortex.ai/docs/authentication
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://solucortex.ai/docs/authentication\nsources:\n- https://solucortex.ai/docs/authentication\n- https://solucortex.ai/docs/quickstart\n- https://solucortex.ai/docs/mcp\ndescription: Authentication schemes for SoluCortex API\nschemes:\n- type: apiKey\n  name: Admin Token\n  evidence: The Admin Token has full access. Never expose it in client code or public repositories.\n  location: header\n  header: X-Admin-Token\n  how_to_obtain: Configured as an environment variable on the server; set X-Admin-Token header with the value of SOLUCORTEX_ADMIN_TOKEN.\n- type: http-bearer\n  name: Project API Key\n  evidence: 'Authorization: Bearer scx_<api_key>'\n  location: header\n  header: Authorization\n  how_to_obtain: Generated automatically when a project is created; additional keys can be created via the UI (Project dashboard → New API Key)\n    or via the Admin API.\ndocs: https://solucortex.ai/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/solucortex-ai/authentication/solucortex-ai-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Knowledge Governance
- Enterprise
- Semantic Search
- Technical Documentation
---
