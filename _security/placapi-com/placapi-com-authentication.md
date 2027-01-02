---
anonymous_access: false
api_key_in: []
api_specs:
- filename: placapi-com-openapi-generated.yml
  format: yaml
  label: PlacApi API
  slug: placapi-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placapi-com/openapi/_ae-authored/placapi-com-openapi-generated.yml
auth_types: []
description: All API calls are authenticated with an API key.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PlacApi Authentication
name_suffix: Authentication
oauth_flows: []
overview: PlacApi declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PlacApi
provider_slug: placapi-com
scheme_count: 2
schemes:
- evidence: 'Incluye la clave en cada petición usando el header x-api-key : curl -X POST ''https://placapi.com/api/consulta'' \ -H ''x-api-key: pk_live_TU_CLAVE'' \'
  header: x-api-key
  how_to_obtain: Crear tu cuenta y generar la clave en el sandbox.
  location: header
  name: x-api-key
  type: apiKey
- evidence: 'También se acepta Authorization: Bearer pk_live_… .'
  header: Authorization
  how_to_obtain: Crear tu cuenta y generar la clave en el sandbox.
  location: header
  name: Authorization
  type: http-bearer
slug: placapi-com-authentication
source_filename: placapi-com-authentication.yml
source_heading: Authentication Profile
source_url: https://placapi.com/docs/autenticacion
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://placapi.com/docs/autenticacion\nsources:\n- https://placapi.com/docs/autenticacion\ndescription: All API calls are authenticated with an API key.\nschemes:\n- type: apiKey\n  name: x-api-key\n  evidence: 'Incluye la clave en cada petición usando el header x-api-key : curl -X POST ''https://placapi.com/api/consulta'' \\ -H ''x-api-key:\n    pk_live_TU_CLAVE'' \\'\n  location: header\n  header: x-api-key\n  how_to_obtain: Crear tu cuenta y generar la clave en el sandbox.\n- type: http-bearer\n  name: Authorization\n  evidence: 'También se acepta Authorization: Bearer pk_live_… .'\n  location: header\n  header: Authorization\n  how_to_obtain: Crear tu cuenta y generar la clave en el sandbox.\ndocs: https://placapi.com/docs/autenticacion\n"
source_yaml_url: https://artifacts.apis.io/placapi-com/authentication/placapi-com-authentication.yml
summary_line: 2 schemes
tags:
- Vehicles
- Colombia
- Data
- REST
---
