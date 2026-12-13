---
anonymous_access: false
api_key_in: []
api_specs:
- filename: klipfolio-openapi-generated.yml
  format: yaml
  label: Klipfolio API
  slug: klipfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klipfolio/openapi/_ae-authored/klipfolio-openapi-generated.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Klipfolio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Klipfolio declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Klipfolio
provider_slug: klipfolio
scheme_count: 2
schemes:
- evidence: The Klipfolio API works with both Basic Authentication and API keys to enable secure authentication.
  header: Authorization
  how_to_obtain: Provide a username and password encoded in the Authorization header using the Basic scheme.
  location: header
  name: Basic Authentication
  type: http-basic
- evidence: 'To use the API key, you must put the following into the header for your query: kf-api-key: your api key'
  header: kf-api-key
  how_to_obtain: Generate an API key from the Klipfolio Dashboard app via the My Profile page or Users (admin).
  location: header
  name: API Key
  type: apiKey
slug: klipfolio-authentication
source_filename: klipfolio-authentication.yml
source_heading: Authentication Profile
source_url: https://apidocs.klipfolio.com/reference/getting-started.md
source_yaml: "generated: '2026-12-05'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://apidocs.klipfolio.com/reference/getting-started.md\nsources:\n- https://apidocs.klipfolio.com/reference/getting-started.md\n- https://apidocs.klipfolio.com/reference/getting-started\ndescription: Authentication\nschemes:\n- type: http-basic\n  name: Basic Authentication\n  evidence: The Klipfolio API works with both Basic Authentication and API keys to enable secure authentication.\n  location: header\n  header: Authorization\n  how_to_obtain: Provide a username and password encoded in the Authorization header using the Basic scheme.\n- type: apiKey\n  name: API Key\n  evidence: 'To use the API key, you must put the following into the header for your query: kf-api-key: your api key'\n  location: header\n  header: kf-api-key\n  how_to_obtain: Generate an API key from the Klipfolio Dashboard app via the My Profile page or Users (admin).\ndocs: https://apidocs.klipfolio.com/reference/getting-started.md\n"
source_yaml_url: https://artifacts.apis.io/klipfolio/authentication/klipfolio-authentication.yml
summary_line: 2 schemes
tags:
- Business Intelligence
- Data Visualization
- Dashboards
- Cloud Saas
- Analytics
---
