---
anonymous_access: false
api_key_in: []
api_specs:
- filename: glide-apps-api-openapi.yml
  format: yaml
  label: Glide Apps API
  slug: glide-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glide/openapi/glide-apps-api-openapi.yml
- filename: glide-jobs-api-openapi.yml
  format: yaml
  label: Glide Jobs API
  slug: glide-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glide/openapi/glide-jobs-api-openapi.yml
- filename: glide-me-api-openapi.yml
  format: yaml
  label: Glide Me API
  slug: glide-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glide/openapi/glide-me-api-openapi.yml
- filename: glide-stashes-api-openapi.yml
  format: yaml
  label: Glide Stashes API
  slug: glide-stashes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glide/openapi/glide-stashes-api-openapi.yml
- filename: glide-tables-api-openapi.yml
  format: yaml
  label: Glide Tables API
  slug: glide-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glide/openapi/glide-tables-api-openapi.yml
auth_types: []
description: Authentication schemes for Glide Classic API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Glide Authentication
name_suffix: Authentication
oauth_flows: []
overview: Glide declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Glide
provider_slug: glide
scheme_count: 1
schemes:
- evidence: 'The Glide API uses bearer token authentication in the request header in the form: Authorization: Bearer <token>'
  header: Authorization
  how_to_obtain: You can find your API auth token in the Glide Data Editor
  location: header
  name: Bearer Token
  type: http-bearer
slug: glide-authentication
source_filename: glide-authentication.yml
source_heading: Authentication Profile
source_url: https://www.glideapps.com/docs/classic-api/general/authentication
source_yaml: "generated: '2026-12-02'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.glideapps.com/docs/classic-api/general/authentication\nsources:\n- https://www.glideapps.com/docs/classic-api/general/authentication\n- https://help.glideapps.com/en/articles/9953354-removing-glide-s-google-drive-authentication\n- https://help.glideapps.com/en/articles/10672619-how-glide-pin-authentication-works\n- https://help.glideapps.com/en/articles/18465442-store-api-keys-and-other-credentials-safely-with-secret-values\ndescription: Authentication schemes for Glide Classic API\nschemes:\n- type: http-bearer\n  name: Bearer Token\n  evidence: 'The Glide API uses bearer token authentication in the request header in the form: Authorization: Bearer <token>'\n  location: header\n  header: Authorization\n  how_to_obtain: You can find your API auth token in the Glide Data Editor\ndocs: https://www.glideapps.com/docs/classic-api/general/authentication\n"
source_yaml_url: https://artifacts.apis.io/glide/authentication/glide-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Low-Code
- No-Code
- App Builder
- Spreadsheets
---
