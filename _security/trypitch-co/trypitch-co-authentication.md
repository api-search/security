---
anonymous_access: false
api_key_in: []
api_specs:
- filename: trypitch-co-credits-api-openapi.yml
  format: yaml
  label: TryPitch Credits API
  slug: trypitch-co-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trypitch-co/openapi/trypitch-co-credits-api-openapi.yml
- filename: trypitch-co-pricing-api-openapi.yml
  format: yaml
  label: TryPitch Pricing API
  slug: trypitch-co-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trypitch-co/openapi/trypitch-co-pricing-api-openapi.yml
- filename: trypitch-co-projects-api-openapi.yml
  format: yaml
  label: TryPitch Projects API
  slug: trypitch-co-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trypitch-co/openapi/trypitch-co-projects-api-openapi.yml
auth_types: []
description: Authentication for TryPitch API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: TryPitch Authentication
name_suffix: Authentication
oauth_flows: []
overview: TryPitch declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: TryPitch
provider_slug: trypitch-co
scheme_count: 2
schemes:
- evidence: Use a bearer token. This is the form to prefer everywhere.
  header: Authorization
  how_to_obtain: Sign in and open trypitch.co/api-keys, press Create key, give it a name, and copy the value.
  location: header
  name: Bearer
  type: http-bearer
- evidence: 'Some MCP clients only let you set a plain header with a plain value. For those, this also works:'
  header: X-API-Key
  how_to_obtain: Sign in and open trypitch.co/api-keys, press Create key, give it a name, and copy the value.
  location: header
  name: X-API-Key
  type: apiKey
slug: trypitch-co-authentication
source_filename: trypitch-co-authentication.yml
source_heading: Authentication Profile
source_url: https://trypitch.co/docs/authentication
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://trypitch.co/docs/authentication\nsources:\n- https://trypitch.co/docs/authentication\n- https://trypitch.co/docs/getting-started\ndescription: Authentication for TryPitch API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Use a bearer token. This is the form to prefer everywhere.\n  location: header\n  header: Authorization\n  how_to_obtain: Sign in and open trypitch.co/api-keys, press Create key, give it a name, and copy the value.\n- type: apiKey\n  name: X-API-Key\n  evidence: 'Some MCP clients only let you set a plain header with a plain value. For those, this also works:'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Sign in and open trypitch.co/api-keys, press Create key, give it a name, and copy the value.\ndocs: https://trypitch.co/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/trypitch-co/authentication/trypitch-co-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Video
- Marketing
- Automation
- Startups
---
