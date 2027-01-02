---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mendel-openapi-generated.yml
  format: yaml
  label: Mendel API
  slug: mendel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mendel/openapi/_ae-authored/mendel-openapi-generated.yml
auth_types: []
description: Authentication schemes for Mendel API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Mendel Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mendel declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Mendel
provider_slug: mendel
scheme_count: 1
schemes:
- evidence: La API pública de Mendel se autentica con una API key que envías en el header X-API-KEY de cada petición.
  header: X-API-KEY
  how_to_obtain: Pide tu API key a tu contacto de Mendel (el aprovisionamiento self-service llega en una próxima versión).
  location: header
  name: X-API-KEY
  type: apiKey
slug: mendel-authentication
source_filename: mendel-authentication.yml
source_heading: Authentication Profile
source_url: https://integrations.app.mendel.com/docs/guias/autenticacion/
source_yaml: "generated: '2026-12-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://integrations.app.mendel.com/docs/guias/autenticacion/\nsources:\n- https://integrations.app.mendel.com/docs/guias/autenticacion/\n- https://integrations.app.mendel.com/en/docs/guias/autenticacion/\ndescription: Authentication schemes for Mendel API\nschemes:\n- type: apiKey\n  name: X-API-KEY\n  evidence: La API pública de Mendel se autentica con una API key que envías en el header X-API-KEY de cada petición.\n  location: header\n  header: X-API-KEY\n  how_to_obtain: Pide tu API key a tu contacto de Mendel (el aprovisionamiento self-service llega en una próxima versión).\nnote: No other authentication methods (OAuth2, http-bearer, etc.) are documented on the provided pages.\ndocs: https://integrations.app.mendel.com/docs/guias/autenticacion/\n"
source_yaml_url: https://artifacts.apis.io/mendel/authentication/mendel-authentication.yml
summary_line: 1 scheme
tags:
- Fintech
- Expense Management
- Corporate Cards
- Automation
- Artificial Intelligence
---
