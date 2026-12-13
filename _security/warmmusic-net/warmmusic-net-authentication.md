---
anonymous_access: false
api_key_in: []
api_specs:
- filename: warmmusic-net-agreements-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Agreements API
  slug: warmmusic-net-agreements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-agreements-api-openapi.yml
- filename: warmmusic-net-analytics-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Analytics API
  slug: warmmusic-net-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-analytics-api-openapi.yml
- filename: warmmusic-net-auth-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Auth API
  slug: warmmusic-net-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-auth-api-openapi.yml
- filename: warmmusic-net-charts-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Charts API
  slug: warmmusic-net-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-charts-api-openapi.yml
- filename: warmmusic-net-events-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Events API
  slug: warmmusic-net-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-events-api-openapi.yml
- filename: warmmusic-net-monitors-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Monitors API
  slug: warmmusic-net-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-monitors-api-openapi.yml
- filename: warmmusic-net-plays-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Plays API
  slug: warmmusic-net-plays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-plays-api-openapi.yml
- filename: warmmusic-net-radio-stations-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Radio Stations API
  slug: warmmusic-net-radio-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-radio-stations-api-openapi.yml
- filename: warmmusic-net-reports-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Reports API
  slug: warmmusic-net-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-reports-api-openapi.yml
- filename: warmmusic-net-songs-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Songs API
  slug: warmmusic-net-songs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-songs-api-openapi.yml
- filename: warmmusic-net-webhooks-api-openapi.yml
  format: yaml
  label: WARM (World Airplay Radio Monitor) Webhooks API
  slug: warmmusic-net-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmmusic-net/openapi/warmmusic-net-webhooks-api-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: WARM (World Airplay Radio Monitor) Authentication
name_suffix: Authentication
oauth_flows: []
overview: WARM (World Airplay Radio Monitor) declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: WARM (World Airplay Radio Monitor)
provider_slug: warmmusic-net
scheme_count: 1
schemes:
- evidence: 'POST /api/v1/auth/exchange with your WARM email and password returns a bearer token (a JWT). Send it as Authorization: Bearer <token> on every other call.'
  header: Authorization
  how_to_obtain: Obtain by POSTing to /api/v1/auth/exchange with email and password.
  location: header
  name: Bearer token
  type: http-bearer
slug: warmmusic-net-authentication
source_filename: warmmusic-net-authentication.yml
source_heading: Authentication Profile
source_url: https://public-api.warmmusic.net/api#/auth
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://public-api.warmmusic.net/api#/auth\nsources:\n- https://public-api.warmmusic.net/api#/auth\n- https://public-api.warmmusic.net/api#/auth/PwExchangeTokenController_exchangePwForToken%24\n- https://public-api.warmmusic.net/api\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'POST /api/v1/auth/exchange with your WARM email and password returns a bearer token (a JWT). Send it as Authorization: Bearer <token>\n    on every other call.'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain by POSTing to /api/v1/auth/exchange with email and password.\ndocs: https://public-api.warmmusic.net/api#/auth\n"
source_yaml_url: https://artifacts.apis.io/warmmusic-net/authentication/warmmusic-net-authentication.yml
summary_line: 1 scheme
tags:
- Music
- Radio
- Analytics
- Monitoring
- Media
---
