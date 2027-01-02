---
anonymous_access: false
api_key_in: []
api_specs:
- filename: cloud-humans-openapi-generated.yml
  format: yaml
  label: Cloud Humans API
  slug: cloud-humans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloud-humans/openapi/_ae-authored/cloud-humans-openapi-generated.yml
auth_types: []
description: Authentication is performed by POSTing email and password to /v1/signin which returns an id_token. The id_token is then used as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Cloud Humans Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cloud Humans declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Cloud Humans
provider_slug: cloud-humans
scheme_count: 1
schemes:
- evidence: 'Send THIS one as `Authorization: Bearer <id_token>`.'
  header: Authorization
  how_to_obtain: 'POST https://api.cloudhumans.com/auth/v1/signin with JSON body {"email": "you@company.com", "password": "••••••••"} returns an id_token.'
  location: header
  name: id_token
  type: http-bearer
slug: cloud-humans-authentication
source_filename: cloud-humans-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.cloudhumans.com/api-reference/cloudchat/v1/auth/authentication/sign-in-and-get-a-token.md
source_yaml: "generated: '2026-12-14'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.cloudhumans.com/api-reference/cloudchat/v1/auth/authentication/sign-in-and-get-a-token.md\nsources:\n- https://docs.cloudhumans.com/api-reference/cloudchat/v1/auth/authentication/sign-in-and-get-a-token.md\n- https://docs.cloudhumans.com/api-reference/cloudchat/v1/auth/authentication/answer-a-sign-in-challenge.md\n- https://docs.cloudhumans.com/api-reference/claudia/v1/auth/authentication/sign-in-and-get-a-token.md\n- https://docs.cloudhumans.com/api-reference/claudia/v1/auth/authentication/answer-a-sign-in-challenge.md\ndescription: Authentication is performed by POSTing email and password to /v1/signin which returns an id_token. The id_token is then used as a\n  Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: id_token\n  evidence: 'Send THIS one as `Authorization: Bearer <id_token>`.'\n  location: header\n  header: Authorization\n\
  \  how_to_obtain: 'POST https://api.cloudhumans.com/auth/v1/signin with JSON body {\"email\": \"you@company.com\", \"password\": \"••••••••\"} returns\n    an id_token.'\nnote: No OAuth2 flows, apiKey, or other schemes are described on the pages.\ndocs: https://docs.cloudhumans.com/api-reference/cloudchat/v1/auth/authentication/sign-in-and-get-a-token.md\n"
source_yaml_url: https://artifacts.apis.io/cloud-humans/authentication/cloud-humans-authentication.yml
summary_line: 1 scheme
tags:
- Company
---
