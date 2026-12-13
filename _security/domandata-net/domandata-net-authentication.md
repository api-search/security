---
anonymous_access: false
api_key_in: []
api_specs:
- filename: domandata-net-openapi.yml
  format: yaml
  label: Domandata Survey Data API
  slug: domandata-net-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domandata-net/openapi/domandata-net-openapi.yml
auth_types: []
description: Domandata API authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Domandata Authentication
name_suffix: Authentication
oauth_flows: []
overview: Domandata declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Domandata
provider_slug: domandata-net
scheme_count: 1
schemes:
- evidence: Pass the key as a Bearer token in the Authorization header.
  header: Authorization
  how_to_obtain: Create an API Key in Settings → Integrations (API Keys section).
  location: header
  name: Bearer
  type: http-bearer
slug: domandata-net-authentication
source_filename: domandata-net-authentication.yml
source_heading: Authentication Profile
source_url: https://www.domandata.net/help/api-keys-survey-responses
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.domandata.net/help/api-keys-survey-responses\nsources:\n- https://www.domandata.net/help/api-keys-survey-responses\n- https://www.domandata.net/help/set-up-saved-credentials\ndescription: Domandata API authentication\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Pass the key as a Bearer token in the Authorization header.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API Key in Settings → Integrations (API Keys section).\nnote: No OAuth2, apiKey, or other authentication methods are documented on the referenced pages.\ndocs: https://www.domandata.net/help/api-keys-survey-responses\n"
source_yaml_url: https://artifacts.apis.io/domandata-net/authentication/domandata-net-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Surveys
- Academic
- Research
- Software
---
