---
anonymous_access: false
api_key_in: []
api_specs:
- filename: talc-dataset-api-openapi.yml
  format: yaml
  label: Talc Dataset API
  slug: talc-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talc/openapi/talc-dataset-api-openapi.yml
- filename: talc-evals-api-openapi.yml
  format: yaml
  label: Talc Evals API
  slug: talc-evals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talc/openapi/talc-evals-api-openapi.yml
- filename: talc-kb-api-openapi.yml
  format: yaml
  label: Talc Kb API
  slug: talc-kb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talc/openapi/talc-kb-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Talc Authentication
name_suffix: Authentication
oauth_flows: []
overview: Talc declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Talc
provider_slug: talc
scheme_count: 1
schemes:
- declared_as: header parameter (not a securityScheme)
  in: header
  name: x-talc-api
  note: Optional in the contract on every operation; the PyPI talc client authenticates with the TALC_AUTH environment variable.
  required: false
  type: apiKey
slug: talc-authentication
source_filename: talc-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Talc authentication\ngenerated: '2026-12-24'\nmethod: derived\nsource: openapi/talc-openapi.yml ; https://pypi.org/pypi/talc/json\nschemes:\n- type: apiKey\n  in: header\n  name: x-talc-api\n  declared_as: header parameter (not a securityScheme)\n  required: false\n  note: Optional in the contract on every operation; the PyPI talc client authenticates with the TALC_AUTH environment variable.\ndocs: https://api.talc.ai/docs\nonboarding: No self-serve signup; the website offers only \"Request Access\".\n"
source_yaml_url: https://artifacts.apis.io/talc/authentication/talc-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Healthcare
- Medical Records
- LLM Evaluation
- Synthetic Data
- Data Extraction
---
