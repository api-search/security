---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rephonic-com-openapi-generated.yml
  format: yaml
  label: Rephonic API
  slug: rephonic-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rephonic-com/openapi/_ae-authored/rephonic-com-openapi-generated.yml
auth_types: []
description: Rephonic uses an API key authentication scheme.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Rephonic Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rephonic declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Rephonic
provider_slug: rephonic-com
scheme_count: 1
schemes:
- evidence: you should send the header X-Rephonic-Api-Key with every request containing the key found on your account page.
  header: X-Rephonic-Api-Key
  location: header
  name: X-Rephonic-Api-Key
  type: apiKey
slug: rephonic-com-authentication
source_filename: rephonic-com-authentication.yml
source_heading: Authentication Profile
source_url: https://rephonic.com/developers
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://rephonic.com/developers\nsources:\n- https://rephonic.com/developers\n- https://help.rephonic.com/start-here/quick-start\ndescription: Rephonic uses an API key authentication scheme.\nschemes:\n- type: apiKey\n  name: X-Rephonic-Api-Key\n  evidence: you should send the header X-Rephonic-Api-Key with every request containing the key found on your account page.\n  location: header\n  header: X-Rephonic-Api-Key\ndocs: https://rephonic.com/developers\n"
source_yaml_url: https://artifacts.apis.io/rephonic-com/authentication/rephonic-com-authentication.yml
summary_line: 1 scheme
tags:
- Podcasts
- Marketing
- Data
- PR
- Software-as-a-Service
---
