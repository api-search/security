---
anonymous_access: false
api_key_in: []
api_specs:
- filename: cdc-gov-app-notifications-api-openapi.yml
  format: yaml
  label: CDC App Notifications API
  slug: cdc-gov-app-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdc-gov/openapi/cdc-gov-app-notifications-api-openapi.yml
- filename: cdc-gov-code-systems-api-openapi.yml
  format: yaml
  label: CDC Code Systems API
  slug: cdc-gov-code-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdc-gov/openapi/cdc-gov-code-systems-api-openapi.yml
- filename: cdc-gov-conditions-api-openapi.yml
  format: yaml
  label: CDC Conditions API
  slug: cdc-gov-conditions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdc-gov/openapi/cdc-gov-conditions-api-openapi.yml
- filename: cdc-gov-configurations-api-openapi.yml
  format: yaml
  label: CDC Configurations API
  slug: cdc-gov-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdc-gov/openapi/cdc-gov-configurations-api-openapi.yml
- filename: cdc-gov-events-api-openapi.yml
  format: yaml
  label: CDC Events API
  slug: cdc-gov-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdc-gov/openapi/cdc-gov-events-api-openapi.yml
- filename: cdc-gov-query-api-openapi.yml
  format: yaml
  label: CDC Query API
  slug: cdc-gov-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdc-gov/openapi/cdc-gov-query-api-openapi.yml
- filename: cdc-gov-query-connector-api-openapi-3-0-api-openapi.yml
  format: yaml
  label: CDC Query Connector API OpenAPI 3.0 API
  slug: cdc-gov-query-connector-api-openapi-3-0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdc-gov/openapi/cdc-gov-query-connector-api-openapi-3-0-api-openapi.yml
- filename: cdc-gov-releases-api-openapi.yml
  format: yaml
  label: CDC Releases API
  slug: cdc-gov-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdc-gov/openapi/cdc-gov-releases-api-openapi.yml
- filename: cdc-gov-simulator-api-openapi.yml
  format: yaml
  label: CDC Simulator API
  slug: cdc-gov-simulator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdc-gov/openapi/cdc-gov-simulator-api-openapi.yml
- filename: cdc-gov-user-api-openapi.yml
  format: yaml
  label: CDC User API
  slug: cdc-gov-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdc-gov/openapi/cdc-gov-user-api-openapi.yml
auth_types: []
description: Authentication methods for Socrata APIs
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: CDC Authentication
name_suffix: Authentication
oauth_flows: []
overview: CDC declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: CDC
provider_slug: cdc-gov
scheme_count: 2
schemes:
- evidence: Requests can be authenticated using HTTP Basic Authentication . You can use your HTTP library’s Basic Auth feature to pass your credentials.
  header: Authorization
  how_to_obtain: Use your username and password or an API key and secret pair. Documentation on how to create and manage API keys can be found here.
  location: header
  name: HTTP Basic Authentication
  type: http-basic
- authorize_url: https://soda.demo.socrata.com/oauth/authorize?client_id=YOUR_AUTH_TOKEN&response_type=code&redirect_uri=YOUR_REDIRECT_URI
  evidence: We support a subset of OAuth 2.0 — the server-based flow with a callback URL — which we believe is more secure than the other flows in the specification.
  flows:
  - authorization_code
  header: Authorization
  how_to_obtain: Register your application to obtain an app token (client_id) and a secret token (client_secret).
  location: header
  name: OAuth 2.0
  type: oauth2
slug: cdc-gov-authentication
source_filename: cdc-gov-authentication.yml
source_heading: Authentication Profile
source_url: https://dev.socrata.com/docs/other/api-keys.html
source_yaml: "generated: '2026-12-09'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://dev.socrata.com/docs/other/api-keys.html\nsources:\n- https://dev.socrata.com/docs/other/api-keys.html\n- https://dev.socrata.com/docs/authentication.html\n- https://dev.socrata.com/docs/authentication\n- https://dev.socrata.com/blog/2014/10/15/app-tokens-registrations-developer-spotlight.html\ndescription: Authentication methods for Socrata APIs\nschemes:\n- type: http-basic\n  name: HTTP Basic Authentication\n  evidence: Requests can be authenticated using HTTP Basic Authentication . You can use your HTTP library’s Basic Auth feature to pass your credentials.\n  location: header\n  header: Authorization\n  how_to_obtain: Use your username and password or an API key and secret pair. Documentation on how to create and manage API keys can be found\n    here.\n- type: oauth2\n  name: OAuth 2.0\n  evidence: We support a subset of OAuth 2.0 — the server-based flow with a callback\
  \ URL — which we believe is more secure than the other flows\n    in the specification.\n  location: header\n  header: Authorization\n  flows:\n  - authorization_code\n  authorize_url: https://soda.demo.socrata.com/oauth/authorize?client_id=YOUR_AUTH_TOKEN&response_type=code&redirect_uri=YOUR_REDIRECT_URI\n  how_to_obtain: Register your application to obtain an app token (client_id) and a secret token (client_secret).\ndocs: https://dev.socrata.com/docs/other/api-keys.html\n"
source_yaml_url: https://artifacts.apis.io/cdc-gov/authentication/cdc-gov-authentication.yml
summary_line: 2 schemes
tags:
- Public Health
- Disease Surveillance
- Vaccination
- Health Statistics
- Government
- Open Data
- Environmental Health
- Mortality
- CDC WONDER
- Epidemiology
- Federal Government
- Healthcare
- Socrata
- WONDER
---
