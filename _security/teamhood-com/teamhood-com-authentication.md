---
anonymous_access: false
api_key_in: []
api_specs:
- filename: teamhood-com-openapi-generated.yml
  format: yaml
  label: Teamhood API
  slug: teamhood-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamhood-com/openapi/_ae-authored/teamhood-com-openapi-generated.yml
auth_types: []
description: Teamhood authentication uses personal tokens.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Teamhood Authentication
name_suffix: Authentication
oauth_flows: []
overview: Teamhood declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Teamhood
provider_slug: teamhood-com
scheme_count: 1
schemes:
- evidence: A script sends the token in the X-Api-Key header of every request.
  header: X-Api-Key
  how_to_obtain: Create a personal token in Settings → Personal tokens and copy its value.
  location: header
  name: Personal Token
  type: apiKey
slug: teamhood-com-authentication
source_filename: teamhood-com-authentication.yml
source_heading: Authentication Profile
source_url: https://help.teamhood.com/get-started/turn-on-two-factor-authentication/
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://help.teamhood.com/get-started/turn-on-two-factor-authentication/\nsources:\n- https://help.teamhood.com/get-started/turn-on-two-factor-authentication/\n- https://help.teamhood.com/integrations/personal-tokens/\ndescription: Teamhood authentication uses personal tokens.\nschemes:\n- type: apiKey\n  name: Personal Token\n  evidence: A script sends the token in the X-Api-Key header of every request.\n  location: header\n  header: X-Api-Key\n  how_to_obtain: Create a personal token in Settings → Personal tokens and copy its value.\nnote: No OAuth2 or other authentication methods are documented on the provided pages.\ndocs: https://help.teamhood.com/get-started/turn-on-two-factor-authentication/\n"
source_yaml_url: https://artifacts.apis.io/teamhood-com/authentication/teamhood-com-authentication.yml
summary_line: 1 scheme
tags:
- Project Management
- Engineering
- Architecture
- Resource Planning
---
