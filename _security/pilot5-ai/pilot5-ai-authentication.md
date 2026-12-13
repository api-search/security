---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pilot5-ai-openapi-generated.yml
  format: yaml
  label: Pilot5.ai API
  slug: pilot5-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pilot5-ai/openapi/_ae-authored/pilot5-ai-openapi-generated.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Pilot5.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pilot5.ai declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Pilot5.ai
provider_slug: pilot5-ai
scheme_count: 1
schemes:
- evidence: 'All requests authenticate with an API key — not a dashboard login session or Clerk JWT: Authorization: Bearer pk_live_xxx'
  header: Authorization
  how_to_obtain: Create an API key in the dashboard at app.pilot5.ai/settings?tab=api — live keys start with pk_live_, test keys with pk_test_.
  location: header
  name: Bearer
  scopes:
  - deliberations:write
  - deliberations:read
  type: http-bearer
slug: pilot5-ai-authentication
source_filename: pilot5-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://pilot5.ai/docs/api
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://pilot5.ai/docs/api\nsources:\n- https://pilot5.ai/docs/api\n- https://pilot5.ai/blog/pilot5-for-india-setup\n- https://pilot5.ai/blog/pilot5-for-india-setup.md\n- https://pilot5.ai/blog/india-pilot5-setup\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'All requests authenticate with an API key — not a dashboard login session or Clerk JWT: Authorization: Bearer pk_live_xxx'\n  location: header\n  header: Authorization\n  scopes:\n  - deliberations:write\n  - deliberations:read\n  how_to_obtain: Create an API key in the dashboard at app.pilot5.ai/settings?tab=api — live keys start with pk_live_, test keys with pk_test_.\nnote: No other authentication schemes (apiKey, oauth2, http-basic, jwt, hmac, mtls, other) are documented.\ndocs: https://pilot5.ai/docs/api\n"
source_yaml_url: https://artifacts.apis.io/pilot5-ai/authentication/pilot5-ai-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Decision-Making
- Platform
- Enterprise
- Collaboration
---
