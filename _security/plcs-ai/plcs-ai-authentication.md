---
anonymous_access: false
api_key_in: []
api_specs:
- filename: plcs-ai-openapi-generated.yml
  format: yaml
  label: PLCs.ai API
  slug: plcs-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plcs-ai/openapi/_ae-authored/plcs-ai-openapi-generated.yml
auth_types: []
description: Authentication schemes for PLCs.ai
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PLCs.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: PLCs.ai declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PLCs.ai
provider_slug: plcs-ai
scheme_count: 1
schemes:
- evidence: Every request carries an API key as a bearer token. The key is the tenant — your organization is resolved from the credential, never from the URL.
  header: Authorization
  how_to_obtain: Created in the app under Settings → API Keys (owner/admin only), revealed once at creation and never again.
  location: header
  name: API Key
  type: http-bearer
slug: plcs-ai-authentication
source_filename: plcs-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://www.plcs.ai/developer/authentication
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.plcs.ai/developer/authentication\nsources:\n- https://www.plcs.ai/developer/authentication\n- https://www.plcs.ai/developer/mcp/authentication\n- https://developer.plcs.ai/authentication\n- https://www.plcs.ai/developer/embed-tokens\ndescription: Authentication schemes for PLCs.ai\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: Every request carries an API key as a bearer token. The key is the tenant — your organization is resolved from the credential, never\n    from the URL.\n  location: header\n  header: Authorization\n  how_to_obtain: Created in the app under Settings → API Keys (owner/admin only), revealed once at creation and never again.\ndocs: https://www.plcs.ai/developer/authentication\n"
source_yaml_url: https://artifacts.apis.io/plcs-ai/authentication/plcs-ai-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Industrial Automation
- PLC
- Documentation
- Troubleshooting
---
