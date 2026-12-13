---
anonymous_access: false
api_key_in: []
api_specs:
- filename: supersaas-com-openapi-generated.yml
  format: yaml
  label: SuperSaaS API
  slug: supersaas-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supersaas-com/openapi/_ae-authored/supersaas-com-openapi-generated.yml
auth_types: []
description: Authentication methods as documented on SuperSaaS
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: SuperSaaS Authentication
name_suffix: Authentication
oauth_flows: []
overview: SuperSaaS declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: SuperSaaS
provider_slug: supersaas-com
scheme_count: 3
schemes:
- evidence: 'Query Parameters : For server-to-server communication, you can send your account name and API key as URL parameters.'
  how_to_obtain: The API key can be found at the bottom of the Account Info page inside your account.
  location: query
  name: Query Parameters
  type: apiKey
- evidence: 'HTTP Basic Authentication : You can provide the account name and API key in the request header. In this case the “username” is your account name and the “password” field should contain your API key.'
  header: Authorization
  how_to_obtain: The API key can be found at the bottom of the Account Info page inside your account.
  location: header
  name: HTTP Basic Authentication
  type: http-basic
- evidence: 'Checksum : To facilitate calling the API from a client-side script, you can authenticate with an MD5 hash.'
  how_to_obtain: The API key can be found at the bottom of the Account Info page inside your account.
  location: query
  name: Checksum
  type: other
slug: supersaas-com-authentication
source_filename: supersaas-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.supersaas.com/info/dev/authentication
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.supersaas.com/info/dev/authentication\nsources:\n- https://www.supersaas.com/info/dev/authentication\n- https://www.supersaas.com/info/doc/getting_started\n- https://www.supersaas.com/info/doc/getting_started/try_it_out\n- https://www.supersaas.com/info/doc/getting_started/schedule_types\ndescription: Authentication methods as documented on SuperSaaS\nschemes:\n- type: apiKey\n  name: Query Parameters\n  evidence: 'Query Parameters : For server-to-server communication, you can send your account name and API key as URL parameters.'\n  location: query\n  how_to_obtain: The API key can be found at the bottom of the Account Info page inside your account.\n- type: http-basic\n  name: HTTP Basic Authentication\n  evidence: 'HTTP Basic Authentication : You can provide the account name and API key in the request header. In this case the “username” is your\n    account name and\
  \ the “password” field should contain your API key.'\n  location: header\n  header: Authorization\n  how_to_obtain: The API key can be found at the bottom of the Account Info page inside your account.\n- type: other\n  name: Checksum\n  evidence: 'Checksum : To facilitate calling the API from a client-side script, you can authenticate with an MD5 hash.'\n  location: query\n  how_to_obtain: The API key can be found at the bottom of the Account Info page inside your account.\nnote: OAuth2 is not described on the provided pages; therefore it is marked as absent.\ndocs: https://www.supersaas.com/info/dev/authentication\n"
source_yaml_url: https://artifacts.apis.io/supersaas-com/authentication/supersaas-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Booking
- Scheduling
- Software-as-a-Service
- Appointments
---
