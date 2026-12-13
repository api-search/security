---
anonymous_access: false
api_key_in: []
api_specs:
- filename: gototus-com-openapi-generated.yml
  format: yaml
  label: GoTotus Shield API
  slug: gototus-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gototus-com/openapi/_ae-authored/gototus-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: GoTotus Shield Authentication
name_suffix: Authentication
oauth_flows: []
overview: GoTotus Shield declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: GoTotus Shield
provider_slug: gototus-com
scheme_count: 1
schemes:
- evidence: Send your Totus API key as a bearer token.
  header: Authorization
  how_to_obtain: Create an API key in the Totus Console ( https://gototus.com/console/apikeys ). Keys look like TTT_... .
  location: header
  name: Totus API key
  type: http-bearer
slug: gototus-com-authentication
source_filename: gototus-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.gototus.com/docs/utility/authenticated/
source_yaml: "generated: '2026-12-11'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.gototus.com/docs/utility/authenticated/\nsources:\n- https://docs.gototus.com/docs/utility/authenticated/\n- https://docs.gototus.com/docs/shield/quickstart/\nschemes:\n- type: http-bearer\n  name: Totus API key\n  evidence: Send your Totus API key as a bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the Totus Console ( https://gototus.com/console/apikeys ). Keys look like TTT_... .\ndocs: https://docs.gototus.com/docs/utility/authenticated/\n"
source_yaml_url: https://artifacts.apis.io/gototus-com/authentication/gototus-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Data
- MCP
- REST
---
