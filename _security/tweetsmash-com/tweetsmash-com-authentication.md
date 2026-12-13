---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tweetsmash-com-bookmarks-api-openapi.yml
  format: yaml
  label: Tweetsmash Bookmarks API
  slug: tweetsmash-com-bookmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetsmash-com/openapi/tweetsmash-com-bookmarks-api-openapi.yml
- filename: tweetsmash-com-exports-api-openapi.yml
  format: yaml
  label: Tweetsmash Exports API
  slug: tweetsmash-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetsmash-com/openapi/tweetsmash-com-exports-api-openapi.yml
- filename: tweetsmash-com-labels-api-openapi.yml
  format: yaml
  label: Tweetsmash Labels API
  slug: tweetsmash-com-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetsmash-com/openapi/tweetsmash-com-labels-api-openapi.yml
- filename: tweetsmash-com-smart-views-api-openapi.yml
  format: yaml
  label: Tweetsmash Smart views API
  slug: tweetsmash-com-smart-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetsmash-com/openapi/tweetsmash-com-smart-views-api-openapi.yml
auth_types: []
description: Authentication for Tweetsmash
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Tweetsmash Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tweetsmash declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Tweetsmash
provider_slug: tweetsmash-com
scheme_count: 1
schemes:
- evidence: 'There is exactly one method: a long-lived **API key** presented as a bearer token.'
  header: Authorization
  how_to_obtain: The user generates a key on the registration page (`https://www.tweetsmash.com/integrations/api`) and provides it out‑of‑band (e.g., as an environment variable).
  location: header
  name: Bearer
  type: http-bearer
slug: tweetsmash-com-authentication
source_filename: tweetsmash-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.tweetsmash.com/auth.md
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.tweetsmash.com/auth.md\nsources:\n- https://www.tweetsmash.com/auth.md\n- https://www.tweetsmash.com/api-docs/getting-started\ndescription: Authentication for Tweetsmash\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'There is exactly one method: a long-lived **API key** presented as a bearer token.'\n  location: header\n  header: Authorization\n  how_to_obtain: The user generates a key on the registration page (`https://www.tweetsmash.com/integrations/api`) and provides it out‑of‑band\n    (e.g., as an environment variable).\nnote: No OAuth flows, client credentials, or other authentication types are supported.\ndocs: https://www.tweetsmash.com/auth.md\n"
source_yaml_url: https://artifacts.apis.io/tweetsmash-com/authentication/tweetsmash-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Bookmarks
- XPlatform
- Artificial Intelligence
---
