---
anonymous_access: false
api_key_in: []
api_specs:
- filename: revorbit-com-openapi-generated.yml
  format: yaml
  label: Revenue Orbit API
  slug: revorbit-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revorbit-com/openapi/_ae-authored/revorbit-com-openapi-generated.yml
auth_types: []
description: Authentication schemes for Revenue Orbit API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Revenue Orbit Authentication
name_suffix: Authentication
oauth_flows: []
overview: Revenue Orbit declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Revenue Orbit
provider_slug: revorbit-com
scheme_count: 1
schemes:
- evidence: 'All Authentication endpoints require JWT authentication via the Authorization: Bearer <token> header.'
  header: Authorization
  how_to_obtain: POST https://crm.revorbit.com/api/auth/login with email and password returns a JWT token in the response body.
  location: header
  name: JWT
  type: http-bearer
slug: revorbit-com-authentication
source_filename: revorbit-com-authentication.yml
source_heading: Authentication Profile
source_url: https://api-docs.revorbit.com/authentication.html
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://api-docs.revorbit.com/authentication.html\nsources:\n- https://api-docs.revorbit.com/authentication.html\n- https://help.revorbit.com/getting-started.html\n- https://api-docs.revorbit.com/getting-started.html\ndescription: Authentication schemes for Revenue Orbit API\nschemes:\n- type: http-bearer\n  name: JWT\n  evidence: 'All Authentication endpoints require JWT authentication via the Authorization: Bearer <token> header.'\n  location: header\n  header: Authorization\n  how_to_obtain: POST https://crm.revorbit.com/api/auth/login with email and password returns a JWT token in the response body.\ndocs: https://api-docs.revorbit.com/authentication.html\n"
source_yaml_url: https://artifacts.apis.io/revorbit-com/authentication/revorbit-com-authentication.yml
summary_line: 1 scheme
tags:
- CRM
- Sales
- Automation
- Software-as-a-Service
- Revenue
---
