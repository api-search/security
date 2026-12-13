---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tbit-app-openapi-generated.yml
  format: yaml
  label: TBit API
  slug: tbit-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tbit-app/openapi/_ae-authored/tbit-app-openapi-generated.yml
auth_types: []
description: Authentication schemes for TBit API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TBit Authentication
name_suffix: Authentication
oauth_flows: []
overview: TBit declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: TBit
provider_slug: tbit-app
scheme_count: 1
schemes:
- evidence: Include your API key in the X-API-Key header with every request.
  header: X-API-Key
  how_to_obtain: Navigate to Settings > API in the TBit dashboard to reveal your API key.
  location: header
  name: X-API-Key
  type: apiKey
slug: tbit-app-authentication
source_filename: tbit-app-authentication.yml
source_heading: Authentication Profile
source_url: https://tbit.app/docs/api/authentication
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://tbit.app/docs/api/authentication\nsources:\n- https://tbit.app/docs/api/authentication\n- https://tbit.app/inicio-rapido\ndescription: Authentication schemes for TBit API\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: Include your API key in the X-API-Key header with every request.\n  location: header\n  header: X-API-Key\n  how_to_obtain: Navigate to Settings > API in the TBit dashboard to reveal your API key.\nnote: No OAuth2, HTTP Bearer, HTTP Basic, JWT, HMAC, MTLS, or other authentication schemes are documented on the provided pages.\ndocs: https://tbit.app/docs/api/authentication\n"
source_yaml_url: https://artifacts.apis.io/tbit-app/authentication/tbit-app-authentication.yml
summary_line: 1 scheme
tags:
- Sales Platform
- AI Agents
- Payments
- CRM
- Catalog
- Calendar
- Integration
---
