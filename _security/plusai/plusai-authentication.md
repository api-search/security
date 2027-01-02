---
anonymous_access: false
api_key_in: []
api_specs:
- filename: plusai-files-api-openapi.yml
  format: yaml
  label: PlusAI Files API
  slug: plusai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plusai/openapi/plusai-files-api-openapi.yml
- filename: plusai-presentation-agent-api-openapi.yml
  format: yaml
  label: PlusAI Presentation Agent API
  slug: plusai-presentation-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plusai/openapi/plusai-presentation-agent-api-openapi.yml
- filename: plusai-presentations-api-openapi.yml
  format: yaml
  label: PlusAI Presentations API
  slug: plusai-presentations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plusai/openapi/plusai-presentations-api-openapi.yml
auth_types: []
description: Authentication methods as published on the page.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PlusAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: PlusAI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PlusAI
provider_slug: plusai
scheme_count: 1
schemes:
- evidence: 'Every request must include an API key as a bearer token:'
  header: Authorization
  location: header
  name: API key bearer token
  type: http-bearer
slug: plusai-authentication
source_filename: plusai-authentication.yml
source_heading: Authentication Profile
source_url: https://guide.plusai.com/apis-for-presentations/api-reference/authentication.md
source_yaml: "generated: '2026-12-19'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://guide.plusai.com/apis-for-presentations/api-reference/authentication.md\nsources:\n- https://guide.plusai.com/apis-for-presentations/api-reference/authentication.md\ndescription: Authentication methods as published on the page.\nschemes:\n- type: http-bearer\n  name: API key bearer token\n  evidence: 'Every request must include an API key as a bearer token:'\n  location: header\n  header: Authorization\ndocs: https://guide.plusai.com/apis-for-presentations/api-reference/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/plusai/authentication/plusai-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Presentation
- Slides
- Productivity
- Marketing
- Company
---
