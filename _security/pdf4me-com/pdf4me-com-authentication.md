---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pdf4me-com-openapi-generated.yml
  format: yaml
  label: PDF4me API
  slug: pdf4me-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf4me-com/openapi/_ae-authored/pdf4me-com-openapi-generated.yml
auth_types: []
description: PDF4me uses an API key passed as a Basic Authorization header for REST API calls.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PDF4me Authentication
name_suffix: Authentication
oauth_flows: []
overview: PDF4me declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PDF4me
provider_slug: pdf4me-com
scheme_count: 1
schemes:
- evidence: 'The skill documents how to authenticate ( Authorization: Basic <your_api_key> )'
  header: Authorization
  how_to_obtain: Obtain the API key from the PDF4me API Portal after registration.
  location: header
  name: API Key
  type: http-basic
slug: pdf4me-com-authentication
source_filename: pdf4me-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.pdf4me.com/general-guidelines/getting-started-api-portal/
source_yaml: "generated: '2026-11-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.pdf4me.com/general-guidelines/getting-started-api-portal/\nsources:\n- https://docs.pdf4me.com/general-guidelines/getting-started-api-portal/\n- https://docs.pdf4me.com/ai-sdks/pdf4me-mcp/getting-started/\n- https://docs.pdf4me.com/ai-sdks/pdf4me-agent-skills/getting-started/\n- https://docs.pdf4me.com/integration/power-automate/getting-started/\ndescription: PDF4me uses an API key passed as a Basic Authorization header for REST API calls.\nschemes:\n- type: http-basic\n  name: API Key\n  evidence: 'The skill documents how to authenticate ( Authorization: Basic <your_api_key> )'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain the API key from the PDF4me API Portal after registration.\nnote: OAuth authentication is mentioned for Power Automate connectors, but no token or authorize URLs or scopes are provided in the documentation.\ndocs: https://docs.pdf4me.com/general-guidelines/getting-started-api-portal/\n"
source_yaml_url: https://artifacts.apis.io/pdf4me-com/authentication/pdf4me-com-authentication.yml
summary_line: 1 scheme
tags:
- PDF
- Documents
- Automation
- Tools
---
