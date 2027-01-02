---
anonymous_access: false
api_key_in: []
api_specs:
- filename: voker-agents-api-openapi.yml
  format: yaml
  label: Voker Agents API
  slug: voker-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voker/openapi/voker-agents-api-openapi.yml
- filename: voker-events-api-openapi.yml
  format: yaml
  label: Voker Events API
  slug: voker-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voker/openapi/voker-events-api-openapi.yml
- filename: voker-fingerprints-api-openapi.yml
  format: yaml
  label: Voker Fingerprints API
  slug: voker-fingerprints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voker/openapi/voker-fingerprints-api-openapi.yml
- filename: voker-people-api-openapi.yml
  format: yaml
  label: Voker People API
  slug: voker-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voker/openapi/voker-people-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Voker Authentication
name_suffix: Authentication
oauth_flows: []
overview: Voker declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Voker
provider_slug: voker
scheme_count: 1
schemes:
- env_var: VOKER_API_KEY
  evidence: Every operation in the published OpenAPI declares a required Authorization header parameter with the example "Bearer 123"; the SDK pages say "Make sure to set the environment variable VOKER_API_KEY."
  format: Bearer <VOKER_API_KEY>
  header: Authorization
  in: header
  name: bearer-api-key
  note: The OpenAPI declares no components.securitySchemes and sets security to []; the requirement is expressed only as a header parameter.
  obtain: Sign up for a free Voker account at https://app.voker.ai/sign-up; the setup page shows the API key to copy.
  scheme: bearer
  type: http
slug: voker-authentication
source_filename: voker-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.voker.ai/sdks/python.md
source_yaml: "name: Voker authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://docs.voker.ai/quickstart\ndocs: https://docs.voker.ai/quickstart\nsources:\n- https://docs.voker.ai/sdks/python.md\n- https://docs.voker.ai/api-reference/create-event.md\n- https://docs.voker.ai/openapi.json\nschemes:\n- name: bearer-api-key\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: Bearer <VOKER_API_KEY>\n  env_var: VOKER_API_KEY\n  obtain: Sign up for a free Voker account at https://app.voker.ai/sign-up; the setup page shows the API key to copy.\n  evidence: Every operation in the published OpenAPI declares a required Authorization header parameter with the example \"Bearer 123\"; the SDK pages say \"Make sure to set the environment variable VOKER_API_KEY.\"\n  note: The OpenAPI declares no components.securitySchemes and sets security to []; the requirement is expressed only as a header parameter.\noauth: false\n"
source_yaml_url: https://artifacts.apis.io/voker/authentication/voker-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Agents
- Agent Analytics
- LLM Observability
- Analytics
- Artificial Intelligence
- SDK
---
