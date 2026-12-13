---
anonymous_access: false
api_key_in: []
api_specs:
- filename: passportcraft-com-categories-api-openapi.yml
  format: yaml
  label: PassportCraft Categories API
  slug: passportcraft-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passportcraft-com/openapi/passportcraft-com-categories-api-openapi.yml
- filename: passportcraft-com-organizations-api-openapi.yml
  format: yaml
  label: PassportCraft Organizations API
  slug: passportcraft-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passportcraft-com/openapi/passportcraft-com-organizations-api-openapi.yml
- filename: passportcraft-com-whoami-api-openapi.yml
  format: yaml
  label: PassportCraft Whoami API
  slug: passportcraft-com-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passportcraft-com/openapi/passportcraft-com-whoami-api-openapi.yml
auth_types: []
description: Authentication schemes for PassportCraft API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PassportCraft Authentication
name_suffix: Authentication
oauth_flows: []
overview: PassportCraft declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PassportCraft
provider_slug: passportcraft-com
scheme_count: 1
schemes:
- evidence: A secret key in the Authorization header is how you reach your own records.
  header: Authorization
  how_to_obtain: API key created in Settings
  location: header
  name: Bearer
  type: http-bearer
slug: passportcraft-com-authentication
source_filename: passportcraft-com-authentication.yml
source_heading: Authentication Profile
source_url: https://passportcraft.com/docs/api/authentication
source_yaml: "generated: '2026-11-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://passportcraft.com/docs/api/authentication\nsources:\n- https://passportcraft.com/docs/api/authentication\n- https://passportcraft.com/docs/api/resources/credentials\n- https://passportcraft.com/docs/api/getting-started\ndescription: Authentication schemes for PassportCraft API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: A secret key in the Authorization header is how you reach your own records.\n  location: header\n  header: Authorization\n  how_to_obtain: API key created in Settings\ndocs: https://passportcraft.com/docs/api/authentication\n"
source_yaml_url: https://artifacts.apis.io/passportcraft-com/authentication/passportcraft-com-authentication.yml
summary_line: 1 scheme
tags:
- Digital Product Passport
- EU Compliance
- Software-as-a-Service
- B2B
- Sustainability
---
