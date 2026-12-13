---
anonymous_access: false
api_key_in: []
api_specs:
- filename: somewhere-tech-openapi-generated.yml
  format: yaml
  label: Somewhere HQ, Inc. API
  slug: somewhere-tech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/somewhere-tech/openapi/_ae-authored/somewhere-tech-openapi-generated.yml
auth_types: []
description: Authentication uses a temporary key returned by the temp‑create endpoint, which is then sent as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Somewhere HQ, Inc. Authentication
name_suffix: Authentication
oauth_flows: []
overview: Somewhere HQ, Inc. declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Somewhere HQ, Inc.
provider_slug: somewhere-tech
scheme_count: 1
schemes:
- evidence: '-H "Authorization: Bearer $KEY"'
  header: Authorization
  how_to_obtain: Obtain a temporary key by POSTing to https://api.somewhere.cloud/v1/auth/temp-create with a JSON body containing a request_key.
  location: header
  name: Bearer
  type: http-bearer
slug: somewhere-tech-authentication
source_filename: somewhere-tech-authentication.yml
source_heading: Authentication Profile
source_url: https://somewhere.cloud/start.txt
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://somewhere.cloud/start.txt\nsources:\n- https://somewhere.cloud/start.txt\ndescription: Authentication uses a temporary key returned by the temp‑create endpoint, which is then sent as a Bearer token in the Authorization\n  header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: '-H \"Authorization: Bearer $KEY\"'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain a temporary key by POSTing to https://api.somewhere.cloud/v1/auth/temp-create with a JSON body containing a request_key.\ndocs: https://somewhere.cloud/start.txt\n"
source_yaml_url: https://artifacts.apis.io/somewhere-tech/authentication/somewhere-tech-authentication.yml
summary_line: 1 scheme
tags:
- Cloud
- Artificial Intelligence
- Platform
- Deployment
- Automation
---
