---
anonymous_access: false
api_key_in: []
api_specs:
- filename: flashback-openapi-generated.yml
  format: yaml
  label: Flashback API
  slug: flashback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flashback/openapi/_ae-authored/flashback-openapi-generated.yml
auth_types: []
description: Authentication methods described in the Flashback documentation
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Flashback Authentication
name_suffix: Authentication
oauth_flows: []
overview: Flashback declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Flashback
provider_slug: flashback
scheme_count: 1
schemes:
- evidence: 'To perform this operation, you must be authenticated by means of one of the following methods: BearerAuth'
  header: Authorization
  how_to_obtain: Token must be obtained through proper OAuth flow
  location: header
  name: BearerAuth
  type: http-bearer
slug: flashback-authentication
source_filename: flashback-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.flashback.tech/support-reference/platform-api-reference/authentication.md
source_yaml: "generated: '2026-12-02'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.flashback.tech/support-reference/platform-api-reference/authentication.md\nsources:\n- https://docs.flashback.tech/support-reference/platform-api-reference/authentication.md\n- https://docs.flashback.tech/support-reference/platform-api-reference/authentication/get__token.md\n- https://docs.flashback.tech/support-reference/platform-api-reference/authentication/delete__token_-tokenid.md\n- https://docs.flashback.tech/support-reference/platform-api-reference/authentication/post__auth_google.md\ndescription: Authentication methods described in the Flashback documentation\nschemes:\n- type: http-bearer\n  name: BearerAuth\n  evidence: 'To perform this operation, you must be authenticated by means of one of the following methods: BearerAuth'\n  location: header\n  header: Authorization\n  how_to_obtain: Token must be obtained through proper OAuth flow\nnote: No OAuth2 flow\
  \ details, API key, or other authentication schemes are explicitly documented on the provided pages.\ndocs: https://docs.flashback.tech/support-reference/platform-api-reference/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/flashback/authentication/flashback-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Consulting
- Agentic Transformation
- Training
---
