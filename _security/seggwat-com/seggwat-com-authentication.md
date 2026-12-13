---
anonymous_access: false
api_key_in: []
api_specs:
- filename: seggwat-com-api-openapi.json
  format: json
  label: SeggWat Service API API
  slug: seggwat-service-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seggwat-com/openapi/_original/seggwat-com-api-openapi.json
auth_types: []
description: End‑User Authentication uses signed JWTs passed as a URL query parameter.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SeggWat Authentication
name_suffix: Authentication
oauth_flows: []
overview: SeggWat declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SeggWat
provider_slug: seggwat-com
scheme_count: 1
schemes:
- evidence: 'Pass the token to the feature portal via URL parameter:'
  how_to_obtain: Generate a short‑lived JWT server‑side using the project signing secret (HS256) and include it in the portal URL as the ?token= query parameter.
  location: query
  name: token
  type: jwt
slug: seggwat-com-authentication
source_filename: seggwat-com-authentication.yml
source_heading: Authentication Profile
source_url: https://seggwat.com/docs/features/portal-authentication
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://seggwat.com/docs/features/portal-authentication\nsources:\n- https://seggwat.com/docs/features/portal-authentication\n- https://seggwat.com/docs/general/quickstart\n- https://seggwat.com/skills/seggwat-setup\ndescription: End‑User Authentication uses signed JWTs passed as a URL query parameter.\nschemes:\n- type: jwt\n  name: token\n  evidence: 'Pass the token to the feature portal via URL parameter:'\n  location: query\n  how_to_obtain: Generate a short‑lived JWT server‑side using the project signing secret (HS256) and include it in the portal URL as the ?token=\n    query parameter.\nnote: No other authentication mechanisms (apiKey, oauth2, http‑bearer, etc.) are documented on the provided pages.\ndocs: https://seggwat.com/docs/features/portal-authentication\n"
source_yaml_url: https://artifacts.apis.io/seggwat-com/authentication/seggwat-com-authentication.yml
summary_line: 1 scheme
tags:
- Feedback
- IndieHackers
- Software-as-a-Service
- Startups
- Widgets
---
