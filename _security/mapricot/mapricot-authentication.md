---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication schemes for Mapricot API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Mapricot Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mapricot declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Mapricot
provider_slug: mapricot
scheme_count: 1
schemes:
- evidence: Every request sends an API key in its Authorization header, as Bearer and the key.
  header: Authorization
  how_to_obtain: Create a key in the dashboard; the full key is shown once when you create it.
  location: header
  name: API Key
  type: http-bearer
slug: mapricot-authentication
source_filename: mapricot-authentication.yml
source_heading: Authentication Profile
source_url: https://mapricot.com/docs/api-keys/
source_yaml: "generated: '2026-12-14'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://mapricot.com/docs/api-keys/\nsources:\n- https://mapricot.com/docs/api-keys/\n- https://mapricot.com/docs/api-keys/\n- https://mapricot.com/docs/getting-started/\n- https://mapricot.com/docs/api-reference/\ndescription: Authentication schemes for Mapricot API\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: Every request sends an API key in its Authorization header, as Bearer and the key.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in the dashboard; the full key is shown once when you create it.\ndocs: https://mapricot.com/docs/api-keys/\n"
source_yaml_url: https://artifacts.apis.io/mapricot/authentication/mapricot-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Maps
- Geocoding
- Routing
- Location
---
