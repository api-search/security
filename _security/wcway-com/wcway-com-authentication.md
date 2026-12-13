---
anonymous_access: false
api_key_in: []
api_specs:
- filename: wcway-com-billing-api-openapi.yml
  format: yaml
  label: wcway Billing API
  slug: wcway-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wcway-com/openapi/wcway-com-billing-api-openapi.yml
- filename: wcway-com-partner-api-openapi.yml
  format: yaml
  label: wcway Partner API
  slug: wcway-com-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wcway-com/openapi/wcway-com-partner-api-openapi.yml
- filename: wcway-com-submissions-api-openapi.yml
  format: yaml
  label: wcway Submissions API
  slug: wcway-com-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wcway-com/openapi/wcway-com-submissions-api-openapi.yml
- filename: wcway-com-toilets-api-openapi.yml
  format: yaml
  label: wcway Toilets API
  slug: wcway-com-toilets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wcway-com/openapi/wcway-com-toilets-api-openapi.yml
auth_types: []
description: Authentication schemes for wcway
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: wcway Authentication
name_suffix: Authentication
oauth_flows: []
overview: wcway declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: wcway
provider_slug: wcway-com
scheme_count: 1
schemes:
- evidence: Register a public client at https://wcway.com/oauth/register. Use authorization code with PKCE S256 and scope `account:events`.
  flows:
  - authorization_code
  how_to_obtain: Register a public client at https://wcway.com/oauth/register.
  name: OAuth2
  scopes:
  - account:events
  type: oauth2
slug: wcway-com-authentication
source_filename: wcway-com-authentication.yml
source_heading: Authentication Profile
source_url: https://wcway.com/auth.md
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://wcway.com/auth.md\nsources:\n- https://wcway.com/auth.md\ndescription: Authentication schemes for wcway\nschemes:\n- type: oauth2\n  name: OAuth2\n  evidence: Register a public client at https://wcway.com/oauth/register. Use authorization code with PKCE S256 and scope `account:events`.\n  flows:\n  - authorization_code\n  scopes:\n  - account:events\n  how_to_obtain: Register a public client at https://wcway.com/oauth/register.\ndocs: https://wcway.com/auth.md\n"
source_yaml_url: https://artifacts.apis.io/wcway-com/authentication/wcway-com-authentication.yml
summary_line: 1 scheme
tags:
- Public Toilets
- Open Data
- Developer API
---
