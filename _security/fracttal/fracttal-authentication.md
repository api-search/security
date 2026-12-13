---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fracttal-activos-api-openapi.yml
  format: yaml
  label: Fracttal Activos API
  slug: fracttal-activos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-activos-api-openapi.yml
- filename: fracttal-almacenes-api-openapi.yml
  format: yaml
  label: Fracttal Almacenes API
  slug: fracttal-almacenes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-almacenes-api-openapi.yml
- filename: fracttal-compania-api-openapi.yml
  format: yaml
  label: Fracttal Compañía API
  slug: fracttal-compania-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-compania-api-openapi.yml
- filename: fracttal-estadistica-de-ejecucion-de-un-dag-api-openapi.yml
  format: yaml
  label: Fracttal Estadistica De Ejecucion De Un Dag API
  slug: fracttal-estadistica-de-ejecucion-de-un-dag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-estadistica-de-ejecucion-de-un-dag-api-openapi.yml
- filename: fracttal-medidores-api-openapi.yml
  format: yaml
  label: Fracttal Medidores API
  slug: fracttal-medidores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-medidores-api-openapi.yml
- filename: fracttal-new-endpoint-1-api-openapi.yml
  format: yaml
  label: Fracttal New Endpoint 1 API
  slug: fracttal-new-endpoint-1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-new-endpoint-1-api-openapi.yml
- filename: fracttal-ordenes-de-trabajo-api-openapi.yml
  format: yaml
  label: Fracttal Órdenes de trabajo API
  slug: fracttal-ordenes-de-trabajo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-ordenes-de-trabajo-api-openapi.yml
- filename: fracttal-presupuesto-api-openapi.yml
  format: yaml
  label: Fracttal Presupuesto API
  slug: fracttal-presupuesto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-presupuesto-api-openapi.yml
- filename: fracttal-recursos-humanos-api-openapi.yml
  format: yaml
  label: Fracttal Recursos humanos API
  slug: fracttal-recursos-humanos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-recursos-humanos-api-openapi.yml
- filename: fracttal-solicitudes-de-material-api-openapi.yml
  format: yaml
  label: Fracttal Solicitudes de material API
  slug: fracttal-solicitudes-de-material-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-solicitudes-de-material-api-openapi.yml
- filename: fracttal-solicitudes-de-trabajo-api-openapi.yml
  format: yaml
  label: Fracttal Solicitudes de trabajo API
  slug: fracttal-solicitudes-de-trabajo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-solicitudes-de-trabajo-api-openapi.yml
- filename: fracttal-tareas-api-openapi.yml
  format: yaml
  label: Fracttal Tareas API
  slug: fracttal-tareas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-tareas-api-openapi.yml
- filename: fracttal-terceros-api-openapi.yml
  format: yaml
  label: Fracttal Terceros API
  slug: fracttal-terceros-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-terceros-api-openapi.yml
- filename: fracttal-transversal-api-openapi.yml
  format: yaml
  label: Fracttal Transversal API
  slug: fracttal-transversal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-transversal-api-openapi.yml
auth_types: []
description: FRACTTAL API usa OAuth 2.0 como protocolo de autenticación para garantizar la seguridad en todas las peticiones HTTP.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Fracttal Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fracttal declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Fracttal
provider_slug: fracttal
scheme_count: 1
schemes:
- authorize_url: https://one.fracttal.com/oauth/authorize
  evidence: FRACTTAL API usa OAuth 2.0 como protocolo de autenticación para garantizar la seguridad en todas las peticiones HTTP.
  flows:
  - client_credentials
  - authorization_code
  how_to_obtain: Configure un Consumidor OAuth en Fracttal One, lo que generará una Clave y un Secreto que se usan para obtener el token.
  name: OAuth 2.0
  token_url: https://one.fracttal.com/oauth/token
  type: oauth2
slug: fracttal-authentication
source_filename: fracttal-authentication.yml
source_heading: Authentication Profile
source_url: https://api.fracttal.com/reference/oauth-2
source_yaml: "generated: '2026-12-02'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://api.fracttal.com/reference/oauth-2\nsources:\n- https://api.fracttal.com/reference/oauth-2\ndescription: FRACTTAL API usa OAuth 2.0 como protocolo de autenticación para garantizar la seguridad en todas las peticiones HTTP.\nschemes:\n- type: oauth2\n  name: OAuth 2.0\n  evidence: FRACTTAL API usa OAuth 2.0 como protocolo de autenticación para garantizar la seguridad en todas las peticiones HTTP.\n  flows:\n  - client_credentials\n  - authorization_code\n  token_url: https://one.fracttal.com/oauth/token\n  authorize_url: https://one.fracttal.com/oauth/authorize\n  how_to_obtain: Configure un Consumidor OAuth en Fracttal One, lo que generará una Clave y un Secreto que se usan para obtener el token.\ndocs: https://api.fracttal.com/reference/oauth-2\n"
source_yaml_url: https://artifacts.apis.io/fracttal/authentication/fracttal-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Maintenance
- Artificial Intelligence
- IoT
- Asset Management
---
