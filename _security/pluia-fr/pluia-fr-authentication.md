---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pluia-fr-openapi-generated.yml
  format: yaml
  label: Pluia API
  slug: pluia-fr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pluia-fr/openapi/_ae-authored/pluia-fr-openapi-generated.yml
auth_types:
- http-bearer
description: Authentication methods for Pluia as published on the OAuth protected resource page.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Pluia Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pluia secures its APIs with http-bearer across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Pluia
provider_slug: pluia-fr
scheme_count: 1
schemes:
- evidence: '"bearer_methods_supported":["header"]'
  header: Authorization
  location: header
  name: Bearer
  scopes:
  - read
  - analyze
  - studio
  - report
  - ask
  - watch
  type: http-bearer
slug: pluia-fr-authentication
source_filename: pluia-fr-authentication.yml
source_heading: Authentication Profile
source_url: https://pluia.fr/.well-known/oauth-protected-resource/mcp
source_yaml: "generated: '2026-12-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://pluia.fr/.well-known/oauth-protected-resource/mcp\nsources:\n- https://pluia.fr/.well-known/oauth-protected-resource/mcp\ndescription: Authentication methods for Pluia as published on the OAuth protected resource page.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: '\"bearer_methods_supported\":[\"header\"]'\n  location: header\n  header: Authorization\n  scopes:\n  - read\n  - analyze\n  - studio\n  - report\n  - ask\n  - watch\ndocs: https://pluia.fr/.well-known/oauth-protected-resource/mcp\n"
source_yaml_url: https://artifacts.apis.io/pluia-fr/authentication/pluia-fr-authentication.yml
summary_line: http-bearer · 1 scheme
tags:
- Company
- UrbanPlanning
- AI
- France
- RealEstate
---
