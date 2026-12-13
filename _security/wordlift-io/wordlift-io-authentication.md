---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: wordlift-io-content-generation-completion-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Completion API
  slug: wordlift-io-content-generation-completion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-completion-api-openapi.yml
- filename: wordlift-io-content-generation-fields-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Fields API
  slug: wordlift-io-content-generation-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-fields-api-openapi.yml
- filename: wordlift-io-content-generation-models-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Models API
  slug: wordlift-io-content-generation-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-models-api-openapi.yml
- filename: wordlift-io-content-generation-presets-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Presets API
  slug: wordlift-io-content-generation-presets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-presets-api-openapi.yml
- filename: wordlift-io-content-generation-records-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Records API
  slug: wordlift-io-content-generation-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-records-api-openapi.yml
- filename: wordlift-io-content-generation-records-export-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Records Export API
  slug: wordlift-io-content-generation-records-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-records-export-api-openapi.yml
- filename: wordlift-io-content-generation-renders-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Renders API
  slug: wordlift-io-content-generation-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-renders-api-openapi.yml
- filename: wordlift-io-content-generation-stats-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Stats API
  slug: wordlift-io-content-generation-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-stats-api-openapi.yml
- filename: wordlift-io-content-generation-syncs-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Syncs API
  slug: wordlift-io-content-generation-syncs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-syncs-api-openapi.yml
- filename: wordlift-io-content-generation-word-biases-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Word biases API
  slug: wordlift-io-content-generation-word-biases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-word-biases-api-openapi.yml
- filename: wordlift-io-content-generations-api-openapi.yml
  format: yaml
  label: WordLift Content Generations API
  slug: wordlift-io-content-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generations-api-openapi.yml
- filename: wordlift-io-question-and-answer-sets-api-openapi.yml
  format: yaml
  label: WordLift Question and Answer Sets API
  slug: wordlift-io-question-and-answer-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-question-and-answer-sets-api-openapi.yml
- filename: wordlift-io-questions-and-answers-api-openapi.yml
  format: yaml
  label: WordLift Questions and Answers API
  slug: wordlift-io-questions-and-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-questions-and-answers-api-openapi.yml
- filename: wordlift-io-rules-api-openapi.yml
  format: yaml
  label: WordLift Rules API
  slug: wordlift-io-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-rules-api-openapi.yml
- filename: wordlift-io-smartcontents-api-openapi.yml
  format: yaml
  label: WordLift Smart Contents API
  slug: wordlift-io-smartcontents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-smartcontents-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: WordLift Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: WordLift secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: WordLift
provider_slug: wordlift-io
scheme_count: 2
schemes:
- description: '`Key {your key}`'
  in: header
  name: ApiKey
  parameter: Authorization
  sources:
  - openapi/wordlift-io-content-generation.yml
  type: apiKey
- flows:
  - authorizationUrl: https://s.wordlift.io/oauth/authorize/
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://s.wordlift.io/oauth/token/
  name: security_oauth2
  sources:
  - openapi/wordlift-io-content-generation.yml
  type: oauth2
slug: wordlift-io-authentication
source_filename: wordlift-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/wordlift-io-content-generation.yml\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: '`Key {your key}`'\n  sources:\n  - openapi/wordlift-io-content-generation.yml\n- name: security_oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://s.wordlift.io/oauth/authorize/\n    tokenUrl: https://s.wordlift.io/oauth/token/\n    scopes: 1\n  sources:\n  - openapi/wordlift-io-content-generation.yml\n"
source_yaml_url: https://artifacts.apis.io/wordlift-io/authentication/wordlift-io-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Artificial Intelligence
- SEO
- Semantic Web
- Knowledge Graph
- Content Optimization
- Company
---
