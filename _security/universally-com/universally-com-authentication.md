---
anonymous_access: false
api_key_in: []
api_specs:
- filename: universally-com-openapi-generated.yml
  format: yaml
  label: Universally API
  slug: universally-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/universally-com/openapi/_ae-authored/universally-com-openapi-generated.yml
auth_types: []
description: Authentication schemes for Universally APIs
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Universally Authentication
name_suffix: Authentication
oauth_flows: []
overview: Universally declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Universally
provider_slug: universally-com
scheme_count: 1
schemes:
- evidence: Every Universally API request is authenticated with an API key passed in the X-API-Key HTTP header.
  header: X-API-Key
  how_to_obtain: 'Project key: generated automatically when you create a project; view in the project''s API Settings. Platform API key: created in the workspace''s API Keys tab.'
  location: header
  name: API Key
  type: apiKey
slug: universally-com-authentication
source_filename: universally-com-authentication.yml
source_heading: Authentication Profile
source_url: https://universally.com/docs/find-your-api-key/
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://universally.com/docs/find-your-api-key/\nsources:\n- https://universally.com/docs/find-your-api-key/\n- https://universally.com/docs/find-your-api-key/\n- https://universally.com/docs/two-factor-authentication/\n- https://universally.com/docs/api-authentication/\ndescription: Authentication schemes for Universally APIs\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Every Universally API request is authenticated with an API key passed in the X-API-Key HTTP header.\n  location: header\n  header: X-API-Key\n  how_to_obtain: 'Project key: generated automatically when you create a project; view in the project''s API Settings. Platform API key: created\n    in the workspace''s API Keys tab.'\nnote: No OAuth2, HTTP Bearer, HTTP Basic, JWT, HMAC, mTLS, or other schemes are documented.\ndocs: https://universally.com/docs/find-your-api-key/\n"
source_yaml_url: https://artifacts.apis.io/universally-com/authentication/universally-com-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Translation
- Multilingual
- SEO
- Software-as-a-Service
---
