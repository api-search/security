---
anonymous_access: false
api_key_in: []
api_specs:
- filename: earendil-openapi-generated.yml
  format: yaml
  label: Earendil API
  slug: earendil-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earendil/openapi/_ae-authored/earendil-openapi-generated.yml
auth_types: []
description: Authentication schemes as described in the provided pages.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Earendil Authentication
name_suffix: Authentication
oauth_flows: []
overview: Earendil declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Earendil
provider_slug: earendil
scheme_count: 1
schemes:
- evidence: 'curl -sS -H "Authorization: Bearer $GITHUB_TOKEN " https://api.github.com/user'
  header: Authorization
  how_to_obtain: Set the environment variable GITHUB_TOKEN with the token value on the host; the placeholder is injected into the VM and used as a Bearer token in the Authorization header.
  location: header
  name: GITHUB_TOKEN
  type: http-bearer
slug: earendil-authentication
source_filename: earendil-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.earendil.com/pi/latest/quickstart
source_yaml: "generated: '2026-12-15'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.earendil.com/pi/latest/quickstart\nsources:\n- https://docs.earendil.com/pi/latest/quickstart\n- https://docs.earendil.com/gondolin/latest/quickstart\ndescription: Authentication schemes as described in the provided pages.\nschemes:\n- type: http-bearer\n  name: GITHUB_TOKEN\n  evidence: 'curl -sS -H \"Authorization: Bearer $GITHUB_TOKEN \" https://api.github.com/user'\n  location: header\n  header: Authorization\n  how_to_obtain: Set the environment variable GITHUB_TOKEN with the token value on the host; the placeholder is injected into the VM and used\n    as a Bearer token in the Authorization header.\ndocs: https://docs.earendil.com/pi/latest/quickstart\n"
source_yaml_url: https://artifacts.apis.io/earendil/authentication/earendil-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Open Source
- Cloud
- Developer Tools
---
