---
anonymous_access: false
api_key_in: []
api_specs:
- filename: texastaxapi-com-counties-api-openapi.yml
  format: yaml
  label: TexasTaxAPI Counties API
  slug: texastaxapi-com-counties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texastaxapi-com/openapi/texastaxapi-com-counties-api-openapi.yml
- filename: texastaxapi-com-lookup-api-openapi.yml
  format: yaml
  label: TexasTaxAPI Lookup API
  slug: texastaxapi-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texastaxapi-com/openapi/texastaxapi-com-lookup-api-openapi.yml
- filename: texastaxapi-com-meta-api-openapi.yml
  format: yaml
  label: TexasTaxAPI Meta API
  slug: texastaxapi-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texastaxapi-com/openapi/texastaxapi-com-meta-api-openapi.yml
- filename: texastaxapi-com-parcels-api-openapi.yml
  format: yaml
  label: TexasTaxAPI Parcels API
  slug: texastaxapi-com-parcels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texastaxapi-com/openapi/texastaxapi-com-parcels-api-openapi.yml
auth_types: []
description: 'Send your API key in an `Authorization: Bearer` header on every request to the API.'
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TexasTaxAPI Authentication
name_suffix: Authentication
oauth_flows: []
overview: TexasTaxAPI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: TexasTaxAPI
provider_slug: texastaxapi-com
scheme_count: 1
schemes:
- evidence: 'Send your API key in an `Authorization: Bearer` header on every request to the API, and keep the key on your server.'
  header: Authorization
  how_to_obtain: Sign in and open your account's API keys page; a new account already has one key, shown on its Get started page, with a copy button.
  location: header
  name: Bearer
  type: http-bearer
slug: texastaxapi-com-authentication
source_filename: texastaxapi-com-authentication.yml
source_heading: Authentication Profile
source_url: https://texastaxapi.com/docs/authentication.md
source_yaml: "generated: '2026-12-11'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://texastaxapi.com/docs/authentication.md\nsources:\n- https://texastaxapi.com/docs/authentication.md\n- https://texastaxapi.com/docs/authentication\n- https://texastaxapi.com/docs/quickstart.md\n- https://texastaxapi.com/docs/quickstart\ndescription: 'Send your API key in an `Authorization: Bearer` header on every request to the API.'\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Send your API key in an `Authorization: Bearer` header on every request to the API, and keep the key on your server.'\n  location: header\n  header: Authorization\n  how_to_obtain: Sign in and open your account's API keys page; a new account already has one key, shown on its Get started page, with a copy\n    button.\nnote: A key starts with `tta_` and must be kept secret.\ndocs: https://texastaxapi.com/docs/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/texastaxapi-com/authentication/texastaxapi-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Tax
- Property
- Texas
---
