---
anonymous_access: false
api_key_in: []
api_specs:
- filename: penguinradar-com-online-queries-api-openapi.yml
  format: yaml
  label: PenguinRadar Online queries API
  slug: penguinradar-com-online-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguinradar-com/openapi/penguinradar-com-online-queries-api-openapi.yml
- filename: penguinradar-com-stored-reads-api-openapi.yml
  format: yaml
  label: PenguinRadar Stored reads API
  slug: penguinradar-com-stored-reads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguinradar-com/openapi/penguinradar-com-stored-reads-api-openapi.yml
auth_types: []
description: Authentication schemes for PenguinRadar API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PenguinRadar Authentication
name_suffix: Authentication
oauth_flows: []
overview: PenguinRadar declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PenguinRadar
provider_slug: penguinradar-com
scheme_count: 1
schemes:
- evidence: Send your Key as a Bearer token with every request.
  header: Authorization
  how_to_obtain: Create, expire and revoke Keys in Developer settings.
  location: header
  name: API Key
  type: http-bearer
slug: penguinradar-com-authentication
source_filename: penguinradar-com-authentication.yml
source_heading: Authentication Profile
source_url: https://penguinradar.com/docs/authentication
source_yaml: "generated: '2026-12-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://penguinradar.com/docs/authentication\nsources:\n- https://penguinradar.com/docs/authentication\n- https://penguinradar.com/login\n- https://penguinradar.com/docs/quickstart\ndescription: Authentication schemes for PenguinRadar API\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: Send your Key as a Bearer token with every request.\n  location: header\n  header: Authorization\n  how_to_obtain: Create, expire and revoke Keys in Developer settings.\ndocs: https://penguinradar.com/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/penguinradar-com/authentication/penguinradar-com-authentication.yml
summary_line: 1 scheme
tags:
- Instagram
- Tracker
- Analytics
- AI
- Public Data
---
