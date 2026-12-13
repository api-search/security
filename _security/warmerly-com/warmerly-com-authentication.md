---
anonymous_access: false
api_key_in: []
api_specs:
- filename: warmerly-com-openapi-generated.yml
  format: yaml
  label: Warmerly API
  slug: warmerly-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmerly-com/openapi/_ae-authored/warmerly-com-openapi-generated.yml
auth_types: []
description: Authentication methods for Warmerly API
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Warmerly Authentication
name_suffix: Authentication
oauth_flows: []
overview: Warmerly declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Warmerly
provider_slug: warmerly-com
scheme_count: 3
schemes:
- evidence: Every request to the Warmerly API is authenticated with an API key, sent as the X-Api-Key header.
  header: X-Api-Key
  how_to_obtain: Sign in to app.warmerly.com, go to Settings > Platform API keys, create a key and copy the secret shown (it starts with wmv_).
  location: header
  name: API key
  type: apiKey
- evidence: 'Any Mobile session The Warmerly Android app Authorization: Bearer <session token>'
  header: Authorization
  how_to_obtain: Log in to the Warmerly Android app; the app provides a session token used as a Bearer token.
  location: header
  name: Signed‑in session token (mobile)
  type: http-bearer
- evidence: Any Signed-in session The Warmerly dashboard in your browser Session cookie
  how_to_obtain: Log in via the Warmerly web dashboard; authentication is maintained via a session cookie.
  location: cookie
  name: Signed‑in session cookie (browser)
  type: http-bearer
slug: warmerly-com-authentication
source_filename: warmerly-com-authentication.yml
source_heading: Authentication Profile
source_url: https://warmerly.com/blog/what-can-a-warmerly-api-key-do-and-what-is-it-blocked-from
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://warmerly.com/blog/what-can-a-warmerly-api-key-do-and-what-is-it-blocked-from\nsources:\n- https://warmerly.com/blog/what-can-a-warmerly-api-key-do-and-what-is-it-blocked-from\n- https://warmerly.com/blog/does-warmerly-have-two-factor-authentication-and-how-do-i-secure-my-account\n- https://warmerly.com/docs/authentication\n- https://warmerly.com/docs/keys\ndescription: Authentication methods for Warmerly API\nschemes:\n- type: apiKey\n  name: API key\n  evidence: Every request to the Warmerly API is authenticated with an API key, sent as the X-Api-Key header.\n  location: header\n  header: X-Api-Key\n  how_to_obtain: Sign in to app.warmerly.com, go to Settings > Platform API keys, create a key and copy the secret shown (it starts with wmv_).\n- type: http-bearer\n  name: Signed‑in session token (mobile)\n  evidence: 'Any Mobile session The Warmerly Android app Authorization:\
  \ Bearer <session token>'\n  location: header\n  header: Authorization\n  how_to_obtain: Log in to the Warmerly Android app; the app provides a session token used as a Bearer token.\n- type: http-bearer\n  name: Signed‑in session cookie (browser)\n  evidence: Any Signed-in session The Warmerly dashboard in your browser Session cookie\n  location: cookie\n  how_to_obtain: Log in via the Warmerly web dashboard; authentication is maintained via a session cookie.\ndocs: https://warmerly.com/blog/what-can-a-warmerly-api-key-do-and-what-is-it-blocked-from\n"
source_yaml_url: https://artifacts.apis.io/warmerly-com/authentication/warmerly-com-authentication.yml
summary_line: 3 schemes
tags:
- Email Warm-up
- Cold Outreach
- Deliverability
- Software-as-a-Service
- Marketing
---
