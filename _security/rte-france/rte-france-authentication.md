---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rte-france-openapi-generated.yml
  format: yaml
  label: RTE Consumption API
  slug: consumption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rte-france/openapi/_ae-authored/rte-france-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: RTE Authentication
name_suffix: Authentication
oauth_flows: []
overview: RTE declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: RTE
provider_slug: rte-france
scheme_count: 2
schemes:
- description: Token requested with POST to the token endpoint using an Authorization Basic header built from the application's client id and secret; grant_type and scope are not passed in the request (the grant type is determined by the application type, Web/Server or Mobile, both currently client_credentials). Tokens carry expires_in (7200 seconds in the guide's example). API calls send Authorization Bearer <token>.
  flow: client_credentials
  token_url: https://digital.iservices.rte-france.com/token/oauth/
  type: oauth2
- description: The API user guide states callers are identified by their OAuth2 token or their PKI certificate.
  source: https://data.rte-france.com/catalog/-/api/doc/user-guide/Consumption/1.2
  type: mutualTLS
slug: rte-france-authentication
source_filename: rte-france-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: RTE authentication\ngenerated: '2026-11-24'\nmethod: searched\nsource: https://data.rte-france.com/documents/20182/22648/EN_GuideOauth2_v5.1.pdf\ndocs: https://data.rte-france.com/documents/20182/22648/EN_GuideOauth2_v5.1.pdf\nschemes:\n- type: oauth2\n  flow: client_credentials\n  token_url: https://digital.iservices.rte-france.com/token/oauth/\n  description: Token requested with POST to the token endpoint using an Authorization Basic header built from the application's client id and secret; grant_type and scope are not passed in the request (the grant type is determined by the application type, Web/Server or Mobile, both currently client_credentials). Tokens carry expires_in (7200 seconds in the guide's example). API calls send Authorization Bearer <token>.\n- type: mutualTLS\n  description: The API user guide states callers are identified by their OAuth2 token or their PKI certificate.\n  source: https://data.rte-france.com/catalog/-/api/doc/user-guide/Consumption/1.2\n\
  prerequisites: Create a Data Portal account, create an application, and subscribe the application to each API (HTTP 403 otherwise).\n"
source_yaml_url: https://artifacts.apis.io/rte-france/authentication/rte-france-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Energy
- Electricity
- Transmission System Operator
- Open Data
- France
- Grid
---
