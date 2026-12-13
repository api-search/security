---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rfp-ai-answers-api-openapi.yml
  format: yaml
  label: Dutchcode B.V. Answers API
  slug: rfp-ai-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rfp-ai/openapi/rfp-ai-answers-api-openapi.yml
- filename: rfp-ai-files-api-openapi.yml
  format: yaml
  label: Dutchcode B.V. Files API
  slug: rfp-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rfp-ai/openapi/rfp-ai-files-api-openapi.yml
- filename: rfp-ai-projects-api-openapi.yml
  format: yaml
  label: Dutchcode B.V. Projects API
  slug: rfp-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rfp-ai/openapi/rfp-ai-projects-api-openapi.yml
auth_types: []
description: Authentication for rfp.ai API used by Claude Desktop
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Dutchcode B.V. Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dutchcode B.V. declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Dutchcode B.V.
provider_slug: rfp-ai
scheme_count: 1
schemes:
- evidence: Make sure you have Bearer before the token in the config
  header: Authorization
  how_to_obtain: Create an API Token in Settings → API & Extensions → API Tokens and copy the token.
  location: header
  name: Bearer Token
  type: http-bearer
slug: rfp-ai-authentication
source_filename: rfp-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://rfp.ai/docs/how-to-connect-claude-desktop-to-rfp-ai/
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://rfp.ai/docs/how-to-connect-claude-desktop-to-rfp-ai/\nsources:\n- https://rfp.ai/docs/how-to-connect-claude-desktop-to-rfp-ai/\ndescription: Authentication for rfp.ai API used by Claude Desktop\nschemes:\n- type: http-bearer\n  name: Bearer Token\n  evidence: Make sure you have Bearer before the token in the config\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API Token in Settings → API & Extensions → API Tokens and copy the token.\ndocs: https://rfp.ai/docs/how-to-connect-claude-desktop-to-rfp-ai/\n"
source_yaml_url: https://artifacts.apis.io/rfp-ai/authentication/rfp-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- RFP
- Automation
- Productivity
---
