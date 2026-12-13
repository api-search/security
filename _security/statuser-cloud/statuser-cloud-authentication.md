---
anonymous_access: false
api_key_in: []
api_specs:
- filename: statuser-cloud-openapi-generated.yml
  format: yaml
  label: Statuser API
  slug: statuser-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statuser-cloud/openapi/_ae-authored/statuser-cloud-openapi-generated.yml
auth_types: []
description: API key authentication using a bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Statuser Authentication
name_suffix: Authentication
oauth_flows: []
overview: Statuser declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Statuser
provider_slug: statuser-cloud
scheme_count: 1
schemes:
- evidence: 'При обращении к API необходимо передавать ключ в заголовке: Authorization: Bearer <your_api_key>'
  header: Authorization
  how_to_obtain: Create an API key in the Statuser dashboard (available on all plans).
  location: header
  name: API key
  type: http-bearer
slug: statuser-cloud-authentication
source_filename: statuser-cloud-authentication.yml
source_heading: Authentication Profile
source_url: https://statuser.cloud/docs/api-keys.md
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://statuser.cloud/docs/api-keys.md\nsources:\n- https://statuser.cloud/docs/api-keys.md\n- https://statuser.cloud/docs/api-keys\n- https://statuser.cloud/docs/getting-started.md\n- https://statuser.cloud/docs/getting-started\ndescription: API key authentication using a bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: API key\n  evidence: 'При обращении к API необходимо передавать ключ в заголовке: Authorization: Bearer <your_api_key>'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the Statuser dashboard (available on all plans).\ndocs: https://statuser.cloud/docs/api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/statuser-cloud/authentication/statuser-cloud-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Monitoring
- Uptime
- Alerts
- Software-as-a-Service
---
