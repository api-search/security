---
anonymous_access: false
api_key_in: []
api_specs:
- filename: trycombined-com-accounts-api-openapi.yml
  format: yaml
  label: Combined Accounts API
  slug: trycombined-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trycombined-com/openapi/trycombined-com-accounts-api-openapi.yml
auth_types: []
description: Authentication uses an HTTP Bearer token sent in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Combined Authentication
name_suffix: Authentication
oauth_flows: []
overview: Combined declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Combined
provider_slug: trycombined-com
scheme_count: 1
schemes:
- evidence: 'For REST and SDK requests, send: Authorization : Bearer YOUR_TOKEN'
  header: Authorization
  how_to_obtain: Create agents in Access (or use WorkOS user access token) to obtain a one‑time‑visible organization API key, then store it as COMBINED_TOKEN.
  location: header
  name: Bearer
  type: http-bearer
slug: trycombined-com-authentication
source_filename: trycombined-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.trycombined.com/docs/getting-started/authentication
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.trycombined.com/docs/getting-started/authentication\nsources:\n- https://www.trycombined.com/docs/getting-started/authentication\n- https://www.trycombined.com/docs/api-reference/authentication\n- https://www.trycombined.com/docs/getting-started/quickstart\n- https://www.trycombined.com/docs/getting-started/onboarding\ndescription: Authentication uses an HTTP Bearer token sent in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'For REST and SDK requests, send: Authorization : Bearer YOUR_TOKEN'\n  location: header\n  header: Authorization\n  how_to_obtain: Create agents in Access (or use WorkOS user access token) to obtain a one‑time‑visible organization API key, then store it as\n    COMBINED_TOKEN.\nnote: No OAuth flow URLs, scopes, or other authentication schemes are documented on the provided pages.\ndocs: https://www.trycombined.com/docs/getting-started/authentication\n"
source_yaml_url: https://artifacts.apis.io/trycombined-com/authentication/trycombined-com-authentication.yml
summary_line: 1 scheme
tags:
- Data
- Artificial Intelligence
- Platform
- Managed
- Business
---
