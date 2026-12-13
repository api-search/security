---
anonymous_access: false
api_key_in: []
api_specs:
- filename: postpone-app-discovery-api-openapi.yml
  format: yaml
  label: Postpone Discovery API
  slug: postpone-app-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postpone-app/openapi/postpone-app-discovery-api-openapi.yml
- filename: postpone-app-documentation-api-openapi.yml
  format: yaml
  label: Postpone Documentation API
  slug: postpone-app-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postpone-app/openapi/postpone-app-documentation-api-openapi.yml
auth_types: []
description: Postpone authenticates requests using personal API keys passed as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Postpone Authentication
name_suffix: Authentication
oauth_flows: []
overview: Postpone declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Postpone
provider_slug: postpone-app
scheme_count: 1
schemes:
- evidence: API Keys must be included in the `Authorization` header of every request to Postpone's API. Use the `Bearer` authentication scheme with your key.
  header: Authorization
  how_to_obtain: Generate a personal API key from Settings > Integrations > Postpone API in your Postpone account.
  location: header
  name: Bearer
  type: http-bearer
slug: postpone-app-authentication
source_filename: postpone-app-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.postpone.app/raw/getting-started/authentication.md
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.postpone.app/raw/getting-started/authentication.md\nsources:\n- https://developers.postpone.app/raw/getting-started/authentication.md\n- https://help.postpone.app/getting-started/signing-up\n- https://developers.postpone.app/raw/getting-started.md\n- https://developers.postpone.app/raw/getting-started/errors.md\ndescription: Postpone authenticates requests using personal API keys passed as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: API Keys must be included in the `Authorization` header of every request to Postpone's API. Use the `Bearer` authentication scheme\n    with your key.\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a personal API key from Settings > Integrations > Postpone API in your Postpone account.\nnote: No OAuth flows, API key query or body parameters, or other\
  \ authentication methods are documented.\ndocs: https://developers.postpone.app/raw/getting-started/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/postpone-app/authentication/postpone-app-authentication.yml
summary_line: 1 scheme
tags:
- Social Media
- Scheduling
- Artificial Intelligence
- Collaboration
- Marketing
---
