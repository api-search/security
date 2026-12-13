---
anonymous_access: false
api_key_in: []
api_specs:
- filename: requiply-com-openapi-generated.yml
  format: yaml
  label: Requiply API
  slug: requiply-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/requiply-com/openapi/_ae-authored/requiply-com-openapi-generated.yml
auth_types: []
description: Clients authenticate by sending the API key as a bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Requiply Authentication
name_suffix: Authentication
oauth_flows: []
overview: Requiply declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Requiply
provider_slug: requiply-com
scheme_count: 1
schemes:
- evidence: 'Every request to the public API, from the SDK or over REST, carries an API key as a bearer token: Authorization: Bearer <api-key>'
  header: Authorization
  how_to_obtain: Create an API key in Settings → Organization → API keys, choose Publishable or Secret, then copy the key from the Save this key now dialog.
  location: header
  name: API Key
  type: http-bearer
slug: requiply-com-authentication
source_filename: requiply-com-authentication.yml
source_heading: Authentication Profile
source_url: https://requiply.com/docs/en/developers/authentication-and-api-keys
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://requiply.com/docs/en/developers/authentication-and-api-keys\nsources:\n- https://requiply.com/docs/en/developers/authentication-and-api-keys\n- https://requiply.com/docs/en/developers/how-to-generate-an-api-token\n- https://requiply.com/docs/en/guides/get-started/sign-in-and-password\n- https://requiply.com/docs/en/guides/settings/integrations/signing\ndescription: Clients authenticate by sending the API key as a bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Every request to the public API, from the SDK or over REST, carries an API key as a bearer token: Authorization: Bearer <api-key>'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in Settings → Organization → API keys, choose Publishable or Secret, then copy the key from the Save this key\n    now dialog.\ndocs: https://requiply.com/docs/en/developers/authentication-and-api-keys\n"
source_yaml_url: https://artifacts.apis.io/requiply-com/authentication/requiply-com-authentication.yml
summary_line: 1 scheme
tags:
- Rental Management
- Asset Management
- Booking Software
- AI Chat
- Payments Integration
- Mobile App
---
