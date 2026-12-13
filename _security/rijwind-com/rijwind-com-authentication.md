---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rijwind-com-geocoding-api-openapi.yml
  format: yaml
  label: Rijwind Geocoding API
  slug: rijwind-com-geocoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rijwind-com/openapi/rijwind-com-geocoding-api-openapi.yml
- filename: rijwind-com-routing-api-openapi.yml
  format: yaml
  label: Rijwind Routing API
  slug: rijwind-com-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rijwind-com/openapi/rijwind-com-routing-api-openapi.yml
- filename: rijwind-com-static-maps-api-openapi.yml
  format: yaml
  label: Rijwind Static Maps API
  slug: rijwind-com-static-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rijwind-com/openapi/rijwind-com-static-maps-api-openapi.yml
- filename: rijwind-com-tiles-api-openapi.yml
  format: yaml
  label: Rijwind Tiles API
  slug: rijwind-com-tiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rijwind-com/openapi/rijwind-com-tiles-api-openapi.yml
auth_types: []
description: Authentication schemes for Rijwind API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Rijwind Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rijwind declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Rijwind
provider_slug: rijwind-com
scheme_count: 2
schemes:
- evidence: Every Rijwind API request requires a Bearer key.
  header: Authorization
  how_to_obtain: Issue an API key in the dashboard; the plaintext key is shown once at creation.
  location: header
  name: Bearer
  type: http-bearer
- evidence: The API also accepts a ?key= query parameter; we recommend against it because keys in query strings end up in proxy logs and browser history.
  how_to_obtain: Issue an API key in the dashboard; the plaintext key is shown once at creation.
  location: query
  name: key
  type: apiKey
slug: rijwind-com-authentication
source_filename: rijwind-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.rijwind.com/authentication
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.rijwind.com/authentication\nsources:\n- https://docs.rijwind.com/authentication\n- https://docs.rijwind.com/quickstart\ndescription: Authentication schemes for Rijwind API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Every Rijwind API request requires a Bearer key.\n  location: header\n  header: Authorization\n  how_to_obtain: Issue an API key in the dashboard; the plaintext key is shown once at creation.\n- type: apiKey\n  name: key\n  evidence: The API also accepts a ?key= query parameter; we recommend against it because keys in query strings end up in proxy logs and browser\n    history.\n  location: query\n  how_to_obtain: Issue an API key in the dashboard; the plaintext key is shown once at creation.\nnote: No OAuth2 flows are documented.\ndocs: https://docs.rijwind.com/authentication\n"
source_yaml_url: https://artifacts.apis.io/rijwind-com/authentication/rijwind-com-authentication.yml
summary_line: 2 schemes
tags:
- Mapping
- Geocoding
- Routing
- Location Data
---
