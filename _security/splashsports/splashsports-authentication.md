---
anonymous_access: false
api_key_in: []
api_specs:
- filename: splashsports-account-api-openapi.yml
  format: yaml
  label: Splashsports Account API
  slug: splashsports-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splashsports/openapi/splashsports-account-api-openapi.yml
- filename: splashsports-activity-api-openapi.yml
  format: yaml
  label: Splashsports Activity API
  slug: splashsports-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splashsports/openapi/splashsports-activity-api-openapi.yml
- filename: splashsports-combos-api-openapi.yml
  format: yaml
  label: Splashsports Combos API
  slug: splashsports-combos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splashsports/openapi/splashsports-combos-api-openapi.yml
- filename: splashsports-discover-api-openapi.yml
  format: yaml
  label: Splashsports Discover API
  slug: splashsports-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splashsports/openapi/splashsports-discover-api-openapi.yml
- filename: splashsports-events-api-openapi.yml
  format: yaml
  label: Splashsports Events API
  slug: splashsports-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splashsports/openapi/splashsports-events-api-openapi.yml
- filename: splashsports-markets-api-openapi.yml
  format: yaml
  label: Splashsports Markets API
  slug: splashsports-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splashsports/openapi/splashsports-markets-api-openapi.yml
- filename: splashsports-orders-api-openapi.yml
  format: yaml
  label: Splashsports Orders API
  slug: splashsports-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splashsports/openapi/splashsports-orders-api-openapi.yml
- filename: splashsports-positions-api-openapi.yml
  format: yaml
  label: Splashsports Positions API
  slug: splashsports-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splashsports/openapi/splashsports-positions-api-openapi.yml
- filename: splashsports-sub-categories-api-openapi.yml
  format: yaml
  label: Splashsports Sub Categories API
  slug: splashsports-sub-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splashsports/openapi/splashsports-sub-categories-api-openapi.yml
auth_types: []
description: Every order and position request is signed with an API key. You compute a signature over the request and send it in three headers.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Splashsports Authentication
name_suffix: Authentication
oauth_flows: []
overview: Splashsports declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Splashsports
provider_slug: splashsports
scheme_count: 2
schemes:
- evidence: Get an API key and sign every order and position request with it.
  header: SPLASH-ACCESS-KEY
  how_to_obtain: Create a key on the API keys page of the Splash web app after your account is verified; you receive a key id and a secret.
  location: header
  name: SPLASH-ACCESS-KEY
  type: apiKey
- evidence: '`SPLASH-ACCESS-SIGNATURE` | `base64(HMAC-SHA256(secret, timestamp + METHOD + path + body))`.'
  header: SPLASH-ACCESS-SIGNATURE
  how_to_obtain: Compute HMAC‑SHA256 of the concatenated timestamp, HTTP method, request path and body using the secret, then base64‑encode the result.
  location: header
  name: SPLASH-ACCESS-SIGNATURE
  type: apiKey
slug: splashsports-authentication
source_filename: splashsports-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.splashsports.com/predictions/authentication.md
source_yaml: "generated: '2026-12-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.splashsports.com/predictions/authentication.md\nsources:\n- https://docs.splashsports.com/predictions/authentication.md\ndescription: Every order and position request is signed with an API key. You compute a signature over the request and send it in three headers.\nschemes:\n- type: apiKey\n  name: SPLASH-ACCESS-KEY\n  evidence: Get an API key and sign every order and position request with it.\n  location: header\n  header: SPLASH-ACCESS-KEY\n  how_to_obtain: Create a key on the API keys page of the Splash web app after your account is verified; you receive a key id and a secret.\n- type: apiKey\n  name: SPLASH-ACCESS-SIGNATURE\n  evidence: '`SPLASH-ACCESS-SIGNATURE` | `base64(HMAC-SHA256(secret, timestamp + METHOD + path + body))`.'\n  location: header\n  header: SPLASH-ACCESS-SIGNATURE\n  how_to_obtain: Compute HMAC‑SHA256 of the concatenated timestamp, HTTP method,\
  \ request path and body using the secret, then base64‑encode the\n    result.\nnote: There are no OAuth2 flows or other authentication types described. 1 extracted row(s) were dropped because their quote was not on the page.\ndocs: https://docs.splashsports.com/predictions/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/splashsports/authentication/splashsports-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Fantasy Sports
- Gaming
- Contests
- Community
---
