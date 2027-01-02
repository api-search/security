---
anonymous_access: false
api_key_in: []
api_specs:
- filename: greyhoundapi-com-breeding-api-openapi.yml
  format: yaml
  label: Greyhound API Breeding API
  slug: greyhoundapi-com-breeding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-breeding-api-openapi.yml
- filename: greyhoundapi-com-dogs-api-openapi.yml
  format: yaml
  label: Greyhound API Dogs API
  slug: greyhoundapi-com-dogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-dogs-api-openapi.yml
- filename: greyhoundapi-com-meetings-api-openapi.yml
  format: yaml
  label: Greyhound API Meetings API
  slug: greyhoundapi-com-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-meetings-api-openapi.yml
- filename: greyhoundapi-com-owners-api-openapi.yml
  format: yaml
  label: Greyhound API Owners API
  slug: greyhoundapi-com-owners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-owners-api-openapi.yml
- filename: greyhoundapi-com-platform-reference-api-openapi.yml
  format: yaml
  label: Greyhound API Platform & reference API
  slug: greyhoundapi-com-platform-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-platform-reference-api-openapi.yml
- filename: greyhoundapi-com-race-commentary-api-openapi.yml
  format: yaml
  label: Greyhound API Race commentary API
  slug: greyhoundapi-com-race-commentary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-race-commentary-api-openapi.yml
- filename: greyhoundapi-com-racecards-api-openapi.yml
  format: yaml
  label: Greyhound API Racecards API
  slug: greyhoundapi-com-racecards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-racecards-api-openapi.yml
- filename: greyhoundapi-com-races-api-openapi.yml
  format: yaml
  label: Greyhound API Races API
  slug: greyhoundapi-com-races-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-races-api-openapi.yml
- filename: greyhoundapi-com-results-api-openapi.yml
  format: yaml
  label: Greyhound API Results API
  slug: greyhoundapi-com-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-results-api-openapi.yml
- filename: greyhoundapi-com-tracks-api-openapi.yml
  format: yaml
  label: Greyhound API Tracks API
  slug: greyhoundapi-com-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-tracks-api-openapi.yml
- filename: greyhoundapi-com-trainers-api-openapi.yml
  format: yaml
  label: Greyhound API Trainers API
  slug: greyhoundapi-com-trainers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-trainers-api-openapi.yml
- filename: greyhoundapi-com-weather-api-openapi.yml
  format: yaml
  label: Greyhound API Weather API
  slug: greyhoundapi-com-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-weather-api-openapi.yml
auth_types: []
description: Authentication schemes for Greyhound API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Greyhound API Authentication
name_suffix: Authentication
oauth_flows: []
overview: Greyhound API declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Greyhound API
provider_slug: greyhoundapi-com
scheme_count: 2
schemes:
- evidence: Send your key with every request, in either of two headers. Both work on every endpoint, on the results stream and on the MCP server, and both are checked the same way.
  header: X-API-Key
  how_to_obtain: Get a free key from the GreyhoundAPI website
  location: header
  name: X-API-Key
  type: apiKey
- evidence: For HTTP clients and libraries that set a bearer token by default.
  header: Authorization
  how_to_obtain: Get a free key from the GreyhoundAPI website
  location: header
  name: Authorization
  type: apiKey
slug: greyhoundapi-com-authentication
source_filename: greyhoundapi-com-authentication.yml
source_heading: Authentication Profile
source_url: https://greyhoundapi.com/documentation/authentication
source_yaml: "generated: '2026-12-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://greyhoundapi.com/documentation/authentication\nsources:\n- https://greyhoundapi.com/documentation/authentication\n- https://greyhoundapi.com/documentation/getting-started\ndescription: Authentication schemes for Greyhound API\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: Send your key with every request, in either of two headers. Both work on every endpoint, on the results stream and on the MCP server,\n    and both are checked the same way.\n  location: header\n  header: X-API-Key\n  how_to_obtain: Get a free key from the GreyhoundAPI website\n- type: apiKey\n  name: Authorization\n  evidence: For HTTP clients and libraries that set a bearer token by default.\n  location: header\n  header: Authorization\n  how_to_obtain: Get a free key from the GreyhoundAPI website\ndocs: https://greyhoundapi.com/documentation/authentication\n"
source_yaml_url: https://artifacts.apis.io/greyhoundapi-com/authentication/greyhoundapi-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Racing
- SportsData
- API
- Greyhound
---
