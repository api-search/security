---
anonymous_access: true
api_key_in: []
api_specs:
- filename: fixyourdocs-io-openapi-generated.yml
  format: yaml
  label: FixYourDocs Hub API
  slug: docs-feedback-hub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixyourdocs-io/openapi/_ae-authored/fixyourdocs-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: FixYourDocs Authentication
name_suffix: Authentication
oauth_flows: []
overview: FixYourDocs declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: FixYourDocs
provider_slug: fixyourdocs-io
scheme_count: 2
schemes:
- description: POST /v1/reports is public and unauthenticated on the FixYourDocs Hub.
  type: none
- description: 'Authorization: Bearer <opaque-token> is OPTIONAL in v0; a receiving server that requires auth MUST respond 401 to anonymous requests.'
  required: false
  scheme: bearer
  type: http
slug: fixyourdocs-io-authentication
source_filename: fixyourdocs-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: FixYourDocs authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://docs.fixyourdocs.io/v0/hub/ ; https://github.com/fixyourdocs/protocol/blob/main/spec/v0/README.md (section 7.1)\ndocs: https://docs.fixyourdocs.io/v0/hub/\nschemes:\n- type: none\n  description: POST /v1/reports is public and unauthenticated on the FixYourDocs Hub.\n- type: http\n  scheme: bearer\n  required: false\n  description: 'Authorization: Bearer <opaque-token> is OPTIONAL in v0; a receiving server that requires auth MUST respond 401 to anonymous requests.'\nnote: Maintainer onboarding (dashboard sign-in, GitHub App, DNS-TXT domain verification) is account-side and not part of the report API.\n"
source_yaml_url: https://artifacts.apis.io/fixyourdocs-io/authentication/fixyourdocs-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Documentation
- AI Agents
- Developer Tools
- Feedback
- MCP
- Open Standard
- GitHub
---
