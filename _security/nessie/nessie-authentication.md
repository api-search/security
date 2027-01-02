---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication schemes for Nessie
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Nessie Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nessie declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Nessie
provider_slug: nessie
scheme_count: 1
schemes:
- evidence: 'Header: Authorization: Bearer sk_nes_v1_...'
  header: Authorization
  how_to_obtain: Create and manage API keys from Settings → Security (API keys on older app versions).
  location: header
  name: API key
  type: http-bearer
slug: nessie-authentication
source_filename: nessie-authentication.yml
source_heading: Authentication Profile
source_url: https://nessielabs.com/docs/api-keys
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://nessielabs.com/docs/api-keys\nsources:\n- https://nessielabs.com/docs/api-keys\n- https://nessielabs.com/docs/setup\n- https://nessielabs.com/docs/agent-access-setup\n- https://nessielabs.com/docs/mcp-setup\ndescription: Authentication schemes for Nessie\nschemes:\n- type: http-bearer\n  name: API key\n  evidence: 'Header: Authorization: Bearer sk_nes_v1_...'\n  location: header\n  header: Authorization\n  how_to_obtain: Create and manage API keys from Settings → Security (API keys on older app versions).\ndocs: https://nessielabs.com/docs/api-keys\n"
source_yaml_url: https://artifacts.apis.io/nessie/authentication/nessie-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Collaboration
- Context Sharing
- Enterprise
---
