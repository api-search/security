---
anonymous_access: false
api_key_in: []
api_specs:
- filename: azul-openapi-generated.yml
  format: yaml
  label: Azul API
  slug: azul-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azul/openapi/_ae-authored/azul-openapi-generated.yml
auth_types: []
description: Authentication for Azul Prime download API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Azul Authentication
name_suffix: Authentication
oauth_flows: []
overview: Azul declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Azul
provider_slug: azul
scheme_count: 1
schemes:
- evidence: '-H "Authorization: Bearer $apikey "'
  header: Authorization
  how_to_obtain: Provide an API key (apikey) as a Bearer token in the Authorization header.
  location: header
  name: Bearer token
  type: http-bearer
slug: azul-authentication
source_filename: azul-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.azul.com/prime/prime-quick-start-apt
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.azul.com/prime/prime-quick-start-apt\nsources:\n- https://docs.azul.com/prime/prime-quick-start-apt\n- https://docs.azul.com/prime/prime-quick-start-yum\n- https://docs.azul.com/prime/prime-quick-start-tar\n- https://docs.azul.com/prime/prime-quick-start-docker\ndescription: Authentication for Azul Prime download API\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: '-H \"Authorization: Bearer $apikey \"'\n  location: header\n  header: Authorization\n  how_to_obtain: Provide an API key (apikey) as a Bearer token in the Authorization header.\ndocs: https://docs.azul.com/prime/prime-quick-start-apt\n"
source_yaml_url: https://artifacts.apis.io/azul/authentication/azul-authentication.yml
summary_line: 1 scheme
tags:
- Java
- Cloud
- Performance
- Security
- Enterprise
---
