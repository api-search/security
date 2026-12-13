---
anonymous_access: false
api_key_in: []
api_specs:
- filename: gordiansoftware-authorization-api-openapi.yml
  format: yaml
  label: Gordiansoftware Authorization API
  slug: gordiansoftware-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gordiansoftware/openapi/gordiansoftware-authorization-api-openapi.yml
- filename: gordiansoftware-basket-api-openapi.yml
  format: yaml
  label: Gordiansoftware Basket API
  slug: gordiansoftware-basket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gordiansoftware/openapi/gordiansoftware-basket-api-openapi.yml
- filename: gordiansoftware-callbacks-api-openapi.yml
  format: yaml
  label: Gordiansoftware Callbacks API
  slug: gordiansoftware-callbacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gordiansoftware/openapi/gordiansoftware-callbacks-api-openapi.yml
- filename: gordiansoftware-cancel-api-openapi.yml
  format: yaml
  label: Gordiansoftware Cancel API
  slug: gordiansoftware-cancel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gordiansoftware/openapi/gordiansoftware-cancel-api-openapi.yml
- filename: gordiansoftware-refunds-api-openapi.yml
  format: yaml
  label: Gordiansoftware Refunds API
  slug: gordiansoftware-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gordiansoftware/openapi/gordiansoftware-refunds-api-openapi.yml
- filename: gordiansoftware-search-api-openapi.yml
  format: yaml
  label: Gordiansoftware Search API
  slug: gordiansoftware-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gordiansoftware/openapi/gordiansoftware-search-api-openapi.yml
- filename: gordiansoftware-trip-api-openapi.yml
  format: yaml
  label: Gordiansoftware Trip API
  slug: gordiansoftware-trip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gordiansoftware/openapi/gordiansoftware-trip-api-openapi.yml
auth_types: []
description: Authentication methods published for Gordian Software API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Gordiansoftware Authentication
name_suffix: Authentication
oauth_flows: []
overview: Gordiansoftware declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Gordiansoftware
provider_slug: gordiansoftware
scheme_count: 2
schemes:
- evidence: The Gordian API uses HTTP Basic Auth header with your API key as the username and a blank password, that is, you do *not* need a password.
  header: Authorization
  how_to_obtain: Contact your account manager to receive an API key.
  location: header
  name: Basic Auth
  type: http-basic
- evidence: After creating a trip, you get a JSON Web Token called `trip_access_token` as an alternative for authentication.
  header: Authorization
  how_to_obtain: Create a trip (direct or indirect) to receive a `trip_access_token`.
  location: header
  name: Bearer JWT
  type: http-bearer
slug: gordiansoftware-authentication
source_filename: gordiansoftware-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.gordiansoftware.com/docs/api-key-and-authentication.md
source_yaml: "generated: '2026-12-02'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.gordiansoftware.com/docs/api-key-and-authentication.md\nsources:\n- https://docs.gordiansoftware.com/docs/api-key-and-authentication.md\n- https://docs.gordiansoftware.com/docs/api-key-and-authentication\n- https://docs.gordiansoftware.com/reference/refresh_trip_access_token-1.md\ndescription: Authentication methods published for Gordian Software API\nschemes:\n- type: http-basic\n  name: Basic Auth\n  evidence: The Gordian API uses HTTP Basic Auth header with your API key as the username and a blank password, that is, you do *not* need a password.\n  location: header\n  header: Authorization\n  how_to_obtain: Contact your account manager to receive an API key.\n- type: http-bearer\n  name: Bearer JWT\n  evidence: After creating a trip, you get a JSON Web Token called `trip_access_token` as an alternative for authentication.\n  location: header\n  header: Authorization\n\
  \  how_to_obtain: Create a trip (direct or indirect) to receive a `trip_access_token`.\nnote: No OAuth2 flows, API key query parameters, or other schemes are documented.\ndocs: https://docs.gordiansoftware.com/docs/api-key-and-authentication.md\n"
source_yaml_url: https://artifacts.apis.io/gordiansoftware/authentication/gordiansoftware-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Travel Tech
- Airline Ancillaries
- API Platform
- Software-as-a-Service
---
