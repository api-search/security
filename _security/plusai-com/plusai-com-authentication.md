---
anonymous_access: false
api_key_in: []
api_specs:
- filename: plusai-com-files-api-openapi.yml
  format: yaml
  label: Plus AI Files API
  slug: plusai-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plusai-com/openapi/plusai-com-files-api-openapi.yml
- filename: plusai-com-presentation-agent-api-openapi.yml
  format: yaml
  label: Plus AI Presentation Agent API
  slug: plusai-com-presentation-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plusai-com/openapi/plusai-com-presentation-agent-api-openapi.yml
- filename: plusai-com-presentations-api-openapi.yml
  format: yaml
  label: Plus AI Presentations API
  slug: plusai-com-presentations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plusai-com/openapi/plusai-com-presentations-api-openapi.yml
auth_types: []
description: 'Every request must include an API key as a bearer token:'
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Plus AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Plus AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Plus AI
provider_slug: plusai-com
scheme_count: 1
schemes:
- evidence: 'Every request must include an API key as a bearer token:'
  header: Authorization
  how_to_obtain: Use the PLUSAI_API_KEY provided by Plus AI on a plan that includes API access.
  location: header
  name: Bearer token
  type: http-bearer
slug: plusai-com-authentication
source_filename: plusai-com-authentication.yml
source_heading: Authentication Profile
source_url: https://guide.plusai.com/apis-for-presentations/api-reference/authentication.md
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://guide.plusai.com/apis-for-presentations/api-reference/authentication.md\nsources:\n- https://guide.plusai.com/apis-for-presentations/api-reference/authentication.md\ndescription: 'Every request must include an API key as a bearer token:'\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'Every request must include an API key as a bearer token:'\n  location: header\n  header: Authorization\n  how_to_obtain: Use the PLUSAI_API_KEY provided by Plus AI on a plan that includes API access.\ndocs: https://guide.plusai.com/apis-for-presentations/api-reference/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/plusai-com/authentication/plusai-com-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Presentation
- Productivity
- Slides
- Automation
---
