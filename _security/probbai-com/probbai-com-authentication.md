---
anonymous_access: false
api_key_in: []
api_specs:
- filename: probbai-com-openapi-generated.yml
  format: yaml
  label: ProbbAI Technologies Private Limited API
  slug: probbai-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probbai-com/openapi/_ae-authored/probbai-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ProbbAI Technologies Private Limited Authentication
name_suffix: Authentication
oauth_flows: []
overview: ProbbAI Technologies Private Limited declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ProbbAI Technologies Private Limited
provider_slug: probbai-com
scheme_count: 1
schemes:
- evidence: 'curl --fail-with-body " $PROBB_URL /api/v1/api-key" \ -H "Authorization: Bearer $PROBB_API_KEY "'
  header: Authorization
  how_to_obtain: Create a key in Settings → Developer → API keys, then copy the key into your secret store.
  location: header
  name: Authorization
  type: http-bearer
slug: probbai-com-authentication
source_filename: probbai-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.probbai.com/api-authentication/
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.probbai.com/api-authentication/\nsources:\n- https://docs.probbai.com/api-authentication/\n- https://docs.probbai.com/getting-started/\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: 'curl --fail-with-body \" $PROBB_URL /api/v1/api-key\" \\ -H \"Authorization: Bearer $PROBB_API_KEY \"'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in Settings → Developer → API keys, then copy the key into your secret store.\ndocs: https://docs.probbai.com/api-authentication/\n"
source_yaml_url: https://artifacts.apis.io/probbai-com/authentication/probbai-com-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Recruiting
- Resume Screening
- Voice Interview
- GDPR
---
