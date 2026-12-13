---
anonymous_access: false
api_key_in: []
api_specs:
- filename: gimmepage-openapi-generated.yml
  format: yaml
  label: GimmePage API
  slug: gimmepage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gimmepage/openapi/_ae-authored/gimmepage-openapi-generated.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: GimmePage Authentication
name_suffix: Authentication
oauth_flows: []
overview: GimmePage declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: GimmePage
provider_slug: gimmepage
scheme_count: 1
schemes:
- evidence: 'Send a request : the address goes in the url parameter, the key in the Authorization header.'
  header: Authorization
  how_to_obtain: API key is on your account page after signing up.
  location: header
  name: Bearer
  type: http-bearer
slug: gimmepage-authentication
source_filename: gimmepage-authentication.yml
source_heading: Authentication Profile
source_url: https://gimmepage.com/docs
source_yaml: "generated: '2026-12-04'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://gimmepage.com/docs\nsources:\n- https://gimmepage.com/docs\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Send a request : the address goes in the url parameter, the key in the Authorization header.'\n  location: header\n  header: Authorization\n  how_to_obtain: API key is on your account page after signing up.\ndocs: https://gimmepage.com/docs\n"
source_yaml_url: https://artifacts.apis.io/gimmepage/authentication/gimmepage-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Web Scraping
- Pay-as-you-go
- Data Extraction
---
