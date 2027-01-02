---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tenna-systems-aois-api-openapi.yml
  format: yaml
  label: Tenna Systems AOIs API
  slug: tenna-systems-aois-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenna-systems/openapi/tenna-systems-aois-api-openapi.yml
- filename: tenna-systems-auth-api-openapi.yml
  format: yaml
  label: Tenna Systems Auth API
  slug: tenna-systems-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenna-systems/openapi/tenna-systems-auth-api-openapi.yml
- filename: tenna-systems-coverage-api-openapi.yml
  format: yaml
  label: Tenna Systems Coverage API
  slug: tenna-systems-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenna-systems/openapi/tenna-systems-coverage-api-openapi.yml
- filename: tenna-systems-geolocations-api-openapi.yml
  format: yaml
  label: Tenna Systems Geolocations API
  slug: tenna-systems-geolocations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenna-systems/openapi/tenna-systems-geolocations-api-openapi.yml
- filename: tenna-systems-jams-api-openapi.yml
  format: yaml
  label: Tenna Systems Jams API
  slug: tenna-systems-jams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenna-systems/openapi/tenna-systems-jams-api-openapi.yml
- filename: tenna-systems-notams-api-openapi.yml
  format: yaml
  label: Tenna Systems NOTAMs API
  slug: tenna-systems-notams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenna-systems/openapi/tenna-systems-notams-api-openapi.yml
- filename: tenna-systems-spoofs-api-openapi.yml
  format: yaml
  label: Tenna Systems Spoofs API
  slug: tenna-systems-spoofs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenna-systems/openapi/tenna-systems-spoofs-api-openapi.yml
- filename: tenna-systems-realtime-api-openapi.yml
  format: yaml
  label: Tenna Systems Realtime API
  slug: tenna-systems-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenna-systems/openapi/tenna-systems-realtime-api-openapi.yml
auth_types: []
description: Authentication schemes for Tenna Systems API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Tenna Systems Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tenna Systems declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Tenna Systems
provider_slug: tenna-systems
scheme_count: 1
schemes:
- evidence: The auth token is used to authenticate and authorize requests to the API endpoints, it should be included in Authorization header as Bearer token.
  header: Authorization
  how_to_obtain: 'POST /v1/auth with a JSON body containing the accessKey (e.g., { "accessKey": "string" }) returns an authToken that is then sent as a Bearer token in the Authorization header.'
  location: header
  name: Bearer
  type: http-bearer
slug: tenna-systems-authentication
source_filename: tenna-systems-authentication.yml
source_heading: Authentication Profile
source_url: https://api.tennasys.com/docs/v1/#/Auth
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://api.tennasys.com/docs/v1/#/Auth\nsources:\n- https://api.tennasys.com/docs/v1/#/Auth\n- https://api.tennasys.com/docs/v1/#/Auth/post_v1_auth\n- https://api.tennasys.com/docs/v1/\ndescription: Authentication schemes for Tenna Systems API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: The auth token is used to authenticate and authorize requests to the API endpoints, it should be included in Authorization header\n    as Bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: 'POST /v1/auth with a JSON body containing the accessKey (e.g., { \"accessKey\": \"string\" }) returns an authToken that is then\n    sent as a Bearer token in the Authorization header.'\ndocs: https://api.tennasys.com/docs/v1/#/Auth\n"
source_yaml_url: https://artifacts.apis.io/tenna-systems/authentication/tenna-systems-authentication.yml
summary_line: 1 scheme
tags:
- Company
- GNSS Interference
- GPS Jamming
- Spoofing Detection
- Electromagnetic Spectrum
- Defense
- Geospatial
- Signals Intelligence
---
