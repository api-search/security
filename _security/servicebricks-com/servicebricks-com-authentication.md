---
anonymous_access: false
api_key_in: []
api_specs:
- filename: servicebricks-com-openapi-generated.yml
  format: yaml
  label: ServiceBricks API
  slug: servicebricks-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/servicebricks-com/openapi/_ae-authored/servicebricks-com-openapi-generated.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ServiceBricks Authentication
name_suffix: Authentication
oauth_flows: []
overview: ServiceBricks declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ServiceBricks
provider_slug: servicebricks-com
scheme_count: 1
schemes:
- evidence: 'Include Authorization: Bearer <token> on Versions, Prompt, and Package requests.'
  header: Authorization
  how_to_obtain: POST /api/v1/Security/Authentication/AuthenticateUserAsync?format=classic with JSON body containing client_id and client_secret.
  location: header
  name: Bearer Token
  type: http-bearer
slug: servicebricks-com-authentication
source_filename: servicebricks-com-authentication.yml
source_heading: Authentication Profile
source_url: https://servicebricks.com/microserviceautomation/authentication/
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://servicebricks.com/microserviceautomation/authentication/\nsources:\n- https://servicebricks.com/microserviceautomation/authentication/\n- https://servicebricks.com/servicebricksdocumentation/getting-started/\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: Bearer Token\n  evidence: 'Include Authorization: Bearer <token> on Versions, Prompt, and Package requests.'\n  location: header\n  header: Authorization\n  how_to_obtain: POST /api/v1/Security/Authentication/AuthenticateUserAsync?format=classic with JSON body containing client_id and client_secret.\nnote: No OAuth2 flows are described; authentication uses a custom endpoint that returns a bearer token.\ndocs: https://servicebricks.com/microserviceautomation/authentication/\n"
source_yaml_url: https://artifacts.apis.io/servicebricks-com/authentication/servicebricks-com-authentication.yml
summary_line: 1 scheme
tags:
- Low-Code
- .NET
- Microservices
- Domain-driven
- Artificial Intelligence
---
