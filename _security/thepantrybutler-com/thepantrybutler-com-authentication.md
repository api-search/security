---
anonymous_access: false
api_key_in: []
api_specs:
- filename: thepantrybutler-com-capture-api-openapi.yml
  format: yaml
  label: The Pantry Butler Capture API
  slug: thepantrybutler-com-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thepantrybutler-com/openapi/thepantrybutler-com-capture-api-openapi.yml
- filename: thepantrybutler-com-cook-tonight-api-openapi.yml
  format: yaml
  label: The Pantry Butler Cook Tonight API
  slug: thepantrybutler-com-cook-tonight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thepantrybutler-com/openapi/thepantrybutler-com-cook-tonight-api-openapi.yml
- filename: thepantrybutler-com-me-api-openapi.yml
  format: yaml
  label: The Pantry Butler Me API
  slug: thepantrybutler-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thepantrybutler-com/openapi/thepantrybutler-com-me-api-openapi.yml
- filename: thepantrybutler-com-pantry-api-openapi.yml
  format: yaml
  label: The Pantry Butler Pantry API
  slug: thepantrybutler-com-pantry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thepantrybutler-com/openapi/thepantrybutler-com-pantry-api-openapi.yml
- filename: thepantrybutler-com-recipes-api-openapi.yml
  format: yaml
  label: The Pantry Butler Recipes API
  slug: thepantrybutler-com-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thepantrybutler-com/openapi/thepantrybutler-com-recipes-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: The Pantry Butler Authentication
name_suffix: Authentication
oauth_flows: []
overview: The Pantry Butler secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: The Pantry Butler
provider_slug: thepantrybutler-com
scheme_count: 1
schemes:
- description: 'A token beginning `pb_live_`. Scopes: read, write. `write` implies `read`.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/thepantrybutler-com-openapi.json
  type: http
slug: thepantrybutler-com-authentication
source_filename: thepantrybutler-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/thepantrybutler-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'A token beginning `pb_live_`. Scopes: read, write. `write` implies `read`.'\n  sources:\n  - openapi/thepantrybutler-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/thepantrybutler-com/authentication/thepantrybutler-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Recipe App
- AI Kitchen Assistant
- Shopping list
- Cooking Creators
- Family Pantry
---
