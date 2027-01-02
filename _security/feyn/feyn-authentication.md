---
anonymous_access: false
api_key_in: []
api_specs:
- filename: feyn-cutout-api-openapi.yml
  format: yaml
  label: Feyn Cutout API
  slug: feyn-cutout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feyn/openapi/feyn-cutout-api-openapi.yml
- filename: feyn-extract-api-openapi.yml
  format: yaml
  label: Feyn Extract API
  slug: feyn-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feyn/openapi/feyn-extract-api-openapi.yml
- filename: feyn-health-api-openapi.yml
  format: yaml
  label: Feyn Health API
  slug: feyn-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feyn/openapi/feyn-health-api-openapi.yml
- filename: feyn-judgments-api-openapi.yml
  format: yaml
  label: Feyn Judgments API
  slug: feyn-judgments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feyn/openapi/feyn-judgments-api-openapi.yml
- filename: feyn-models-api-openapi.yml
  format: yaml
  label: Feyn Models API
  slug: feyn-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feyn/openapi/feyn-models-api-openapi.yml
- filename: feyn-observability-api-openapi.yml
  format: yaml
  label: Feyn Observability API
  slug: feyn-observability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feyn/openapi/feyn-observability-api-openapi.yml
- filename: feyn-projects-api-openapi.yml
  format: yaml
  label: Feyn Projects API
  slug: feyn-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feyn/openapi/feyn-projects-api-openapi.yml
- filename: feyn-scores-api-openapi.yml
  format: yaml
  label: Feyn Scores API
  slug: feyn-scores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feyn/openapi/feyn-scores-api-openapi.yml
- filename: feyn-systemone-api-openapi.yml
  format: yaml
  label: Feyn Systemone API
  slug: feyn-systemone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feyn/openapi/feyn-systemone-api-openapi.yml
- filename: feyn-traces-api-openapi.yml
  format: yaml
  label: Feyn Traces API
  slug: feyn-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feyn/openapi/feyn-traces-api-openapi.yml
- filename: feyn-tune-api-openapi.yml
  format: yaml
  label: Feyn Tune API
  slug: feyn-tune-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feyn/openapi/feyn-tune-api-openapi.yml
- filename: feyn-chat-completions-api-openapi.yml
  format: yaml
  label: Feyn Chat Completions API
  slug: feyn-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feyn/openapi/feyn-chat-completions-api-openapi.yml
auth_types: []
description: Authentication schemes for Feyn API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Feyn Authentication
name_suffix: Authentication
oauth_flows: []
overview: Feyn declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Feyn
provider_slug: feyn
scheme_count: 1
schemes:
- evidence: 'Authenticate with a workspace API key in the Authorization header: `Authorization: Bearer fn_...`.'
  header: Authorization
  how_to_obtain: Create and revoke keys on the API keys page of the dashboard.
  location: header
  name: Workspace API key
  type: http-bearer
slug: feyn-authentication
source_filename: feyn-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.feyn.ai/authentication.md
source_yaml: "generated: '2026-12-16'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.feyn.ai/authentication.md\nsources:\n- https://docs.feyn.ai/authentication.md\n- https://docs.feyn.ai/quickstart.md\ndescription: Authentication schemes for Feyn API\nschemes:\n- type: http-bearer\n  name: Workspace API key\n  evidence: 'Authenticate with a workspace API key in the Authorization header: `Authorization: Bearer fn_...`.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create and revoke keys on the API keys page of the dashboard.\nnote: Feyn does not use OAuth; the only authentication method is a bearer token sent in the Authorization header.\ndocs: https://docs.feyn.ai/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/feyn/authentication/feyn-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Inference
- Developer Platform
---
