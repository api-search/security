---
anonymous_access: false
api_key_in: []
auth_types: []
description: Boat API uses API keys that are sent as Bearer tokens in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Boat Authentication
name_suffix: Authentication
oauth_flows: []
overview: Boat declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Boat
provider_slug: boat
scheme_count: 1
schemes:
- evidence: 'Send it as a bearer token:'
  header: Authorization
  how_to_obtain: Create a scoped API key via the CLI (`boat api-key create …`) or the API (`POST https://boat.dev/api/v1/api-keys/scoped`).
  location: header
  name: Bearer
  type: http-bearer
slug: boat-authentication
source_filename: boat-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.boat.dev/api-keys.md
source_yaml: "generated: '2026-12-13'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.boat.dev/api-keys.md\nsources:\n- https://docs.boat.dev/api-keys.md\n- https://docs.boat.dev/api-keys/scopes.md\n- https://docs.boat.dev/api-keys/create-and-list.md\n- https://docs.boat.dev/api-keys/store-rotate-revoke.md\ndescription: Boat API uses API keys that are sent as Bearer tokens in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Send it as a bearer token:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a scoped API key via the CLI (`boat api-key create …`) or the API (`POST https://boat.dev/api/v1/api-keys/scoped`).\ndocs: https://docs.boat.dev/api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/boat/authentication/boat-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Sandbox
- Cloud
- Development
---
