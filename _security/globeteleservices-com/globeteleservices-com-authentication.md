---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication schemes for Globe Teleservices CPaaS+ API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Globe Teleservices Pte. Limited Authentication
name_suffix: Authentication
oauth_flows: []
overview: Globe Teleservices Pte. Limited declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Globe Teleservices Pte. Limited
provider_slug: globeteleservices-com
scheme_count: 1
schemes:
- evidence: "All secured endpoints use a bearer token in the Authorization header: \n Authorization : Bearer YOUR_API_TOKEN"
  header: Authorization
  how_to_obtain: Generate a token in the CPaaS+ portal under the API tab, add a new token, then copy and store it securely.
  location: header
  name: Bearer
  type: http-bearer
slug: globeteleservices-com-authentication
source_filename: globeteleservices-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.mintlify.app/api-reference/authentication.md
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.mintlify.app/api-reference/authentication.md\nsources:\n- https://docs.mintlify.app/api-reference/authentication.md\n- https://globeteleservices.mintlify.site/docs/authentication\n- https://docs.mintlify.app/api-reference/authentication\n- https://docs.mintlify.site/api-reference/authentication\ndescription: Authentication schemes for Globe Teleservices CPaaS+ API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: \"All secured endpoints use a bearer token in the Authorization header: \\n Authorization : Bearer YOUR_API_TOKEN\"\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a token in the CPaaS+ portal under the API tab, add a new token, then copy and store it securely.\ndocs: https://docs.mintlify.app/api-reference/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/globeteleservices-com/authentication/globeteleservices-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- CPaaS
- Messaging
- Voice
- Artificial Intelligence
---
