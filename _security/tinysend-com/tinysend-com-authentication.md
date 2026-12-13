---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tinysend-com-v1-openapi.json
  format: json
  label: tinysend API V1 API
  slug: tinysend-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinysend-com/openapi/_original/tinysend-com-v1-openapi.json
auth_types: []
description: Authentication methods published on Tinysend documentation.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Tinysend Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tinysend declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Tinysend
provider_slug: tinysend-com
scheme_count: 1
schemes:
- evidence: 'Include the credential in the Authorization header:


    ```

    Authorization: Bearer sk_...

    ```'
  header: Authorization
  how_to_obtain: Returned in response fields such as "credential" after agent registration or claim completion.
  location: header
  name: Bearer Token
  type: http-bearer
slug: tinysend-com-authentication
source_filename: tinysend-com-authentication.yml
source_heading: Authentication Profile
source_url: https://tinysend.com/developers/better-auth
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://tinysend.com/developers/better-auth\nsources:\n- https://tinysend.com/developers/better-auth\n- https://tinysend.com/auth.md\n- https://tinysend.com/developers/better-auth.md\n- https://tinysend.com/developers/mailgun\ndescription: Authentication methods published on Tinysend documentation.\nschemes:\n- type: http-bearer\n  name: Bearer Token\n  evidence: 'Include the credential in the Authorization header:\n\n\n    ```\n\n    Authorization: Bearer sk_...\n\n    ```'\n  location: header\n  header: Authorization\n  how_to_obtain: Returned in response fields such as \"credential\" after agent registration or claim completion.\ndocs: https://tinysend.com/developers/better-auth\n"
source_yaml_url: https://artifacts.apis.io/tinysend-com/authentication/tinysend-com-authentication.yml
summary_line: 1 scheme
tags:
- Email
- Marketing
- Software-as-a-Service
- List Management
- Small Business
---
