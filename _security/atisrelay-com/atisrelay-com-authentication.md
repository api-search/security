---
anonymous_access: false
api_key_in: []
api_specs:
- filename: atisrelay-com-account-api-openapi.yml
  format: yaml
  label: ATIS Relay Account API
  slug: atisrelay-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-account-api-openapi.yml
- filename: atisrelay-com-aircraft-activity-api-openapi.yml
  format: yaml
  label: ATIS Relay Aircraft activity API
  slug: atisrelay-com-aircraft-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-aircraft-activity-api-openapi.yml
- filename: atisrelay-com-aircraft-registry-api-openapi.yml
  format: yaml
  label: ATIS Relay Aircraft registry API
  slug: atisrelay-com-aircraft-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-aircraft-registry-api-openapi.yml
- filename: atisrelay-com-airports-api-openapi.yml
  format: yaml
  label: ATIS Relay Airports API
  slug: atisrelay-com-airports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-airports-api-openapi.yml
- filename: atisrelay-com-app-api-openapi.yml
  format: yaml
  label: ATIS Relay App API
  slug: atisrelay-com-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-app-api-openapi.yml
- filename: atisrelay-com-atis-and-awos-api-openapi.yml
  format: yaml
  label: ATIS Relay ATIS and AWOS API
  slug: atisrelay-com-atis-and-awos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-atis-and-awos-api-openapi.yml
- filename: atisrelay-com-audio-api-openapi.yml
  format: yaml
  label: ATIS Relay Audio API
  slug: atisrelay-com-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-audio-api-openapi.yml
- filename: atisrelay-com-d-atis-api-openapi.yml
  format: yaml
  label: ATIS Relay D ATIS API
  slug: atisrelay-com-d-atis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-d-atis-api-openapi.yml
- filename: atisrelay-com-live-traffic-api-openapi.yml
  format: yaml
  label: ATIS Relay Live traffic API
  slug: atisrelay-com-live-traffic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-live-traffic-api-openapi.yml
- filename: atisrelay-com-routes-api-openapi.yml
  format: yaml
  label: ATIS Relay Routes API
  slug: atisrelay-com-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-routes-api-openapi.yml
- filename: atisrelay-com-schedules-api-openapi.yml
  format: yaml
  label: ATIS Relay Schedules API
  slug: atisrelay-com-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-schedules-api-openapi.yml
- filename: atisrelay-com-waypoints-api-openapi.yml
  format: yaml
  label: ATIS Relay Waypoints API
  slug: atisrelay-com-waypoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-waypoints-api-openapi.yml
- filename: atisrelay-com-weather-api-openapi.yml
  format: yaml
  label: ATIS Relay Weather API
  slug: atisrelay-com-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atisrelay-com/openapi/atisrelay-com-weather-api-openapi.yml
auth_types: []
description: ATIS Relay uses an API key sent in the X-Api-Key request header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ATIS Relay Authentication
name_suffix: Authentication
oauth_flows: []
overview: ATIS Relay declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ATIS Relay
provider_slug: atisrelay-com
scheme_count: 1
schemes:
- evidence: 'Send that key on every request: X-Api-Key: YOUR_API_KEY'
  header: X-Api-Key
  how_to_obtain: Create a free ATIS Relay account and issue a key under Account, API key.
  location: header
  name: X-Api-Key
  type: apiKey
slug: atisrelay-com-authentication
source_filename: atisrelay-com-authentication.yml
source_heading: Authentication Profile
source_url: https://atisrelay.com/getting-started
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://atisrelay.com/getting-started\nsources:\n- https://atisrelay.com/getting-started\ndescription: ATIS Relay uses an API key sent in the X-Api-Key request header.\nschemes:\n- type: apiKey\n  name: X-Api-Key\n  evidence: 'Send that key on every request: X-Api-Key: YOUR_API_KEY'\n  location: header\n  header: X-Api-Key\n  how_to_obtain: Create a free ATIS Relay account and issue a key under Account, API key.\ndocs: https://atisrelay.com/getting-started\n"
source_yaml_url: https://artifacts.apis.io/atisrelay-com/authentication/atisrelay-com-authentication.yml
summary_line: 1 scheme
tags:
- Aviation
- Weather
- Data
- ATIS
---
