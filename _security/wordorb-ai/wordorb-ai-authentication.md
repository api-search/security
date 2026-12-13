---
anonymous_access: false
api_key_in: []
api_specs:
- filename: wordorb-ai-account-api-openapi.yml
  format: yaml
  label: Word Orb Account API
  slug: wordorb-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordorb-ai/openapi/wordorb-ai-account-api-openapi.yml
- filename: wordorb-ai-integrations-api-openapi.yml
  format: yaml
  label: Word Orb Integrations API
  slug: wordorb-ai-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordorb-ai/openapi/wordorb-ai-integrations-api-openapi.yml
- filename: wordorb-ai-knowledge-graph-api-openapi.yml
  format: yaml
  label: Word Orb Knowledge Graph API
  slug: wordorb-ai-knowledge-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordorb-ai/openapi/wordorb-ai-knowledge-graph-api-openapi.yml
- filename: wordorb-ai-lesson-orb-api-openapi.yml
  format: yaml
  label: Word Orb Lesson Orb API
  slug: wordorb-ai-lesson-orb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordorb-ai/openapi/wordorb-ai-lesson-orb-api-openapi.yml
- filename: wordorb-ai-quiz-orb-api-openapi.yml
  format: yaml
  label: Word Orb Quiz Orb API
  slug: wordorb-ai-quiz-orb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordorb-ai/openapi/wordorb-ai-quiz-orb-api-openapi.yml
- filename: wordorb-ai-search-api-openapi.yml
  format: yaml
  label: Word Orb Search API
  slug: wordorb-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordorb-ai/openapi/wordorb-ai-search-api-openapi.yml
- filename: wordorb-ai-system-api-openapi.yml
  format: yaml
  label: Word Orb System API
  slug: wordorb-ai-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordorb-ai/openapi/wordorb-ai-system-api-openapi.yml
- filename: wordorb-ai-text-orb-api-openapi.yml
  format: yaml
  label: Word Orb Text Orb API
  slug: wordorb-ai-text-orb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordorb-ai/openapi/wordorb-ai-text-orb-api-openapi.yml
- filename: wordorb-ai-word-orb-api-openapi.yml
  format: yaml
  label: Word Orb Word Orb API
  slug: wordorb-ai-word-orb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordorb-ai/openapi/wordorb-ai-word-orb-api-openapi.yml
auth_types: []
description: Authentication for Word Orb API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Word Orb Authentication
name_suffix: Authentication
oauth_flows: []
overview: Word Orb declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Word Orb
provider_slug: wordorb-ai
scheme_count: 1
schemes:
- evidence: 'curl -H "Authorization: Bearer wo_YOUR_KEY" https://wordorb.ai/api/word/courage'
  header: Authorization
  how_to_obtain: Obtain an API key by POSTing to https://wordorb.ai/api/signup (response includes a "key" field starting with wo_). Use that key as the Bearer token in the Authorization header.
  location: header
  name: Bearer
  type: http-bearer
slug: wordorb-ai-authentication
source_filename: wordorb-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://wordorb.ai/docs/quickstart
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://wordorb.ai/docs/quickstart\nsources:\n- https://wordorb.ai/docs/quickstart\ndescription: Authentication for Word Orb API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'curl -H \"Authorization: Bearer wo_YOUR_KEY\" https://wordorb.ai/api/word/courage'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain an API key by POSTing to https://wordorb.ai/api/signup (response includes a \"key\" field starting with wo_). Use that key\n    as the Bearer token in the Authorization header.\ndocs: https://wordorb.ai/docs/quickstart\n"
source_yaml_url: https://artifacts.apis.io/wordorb-ai/authentication/wordorb-ai-authentication.yml
summary_line: 1 scheme
tags:
- Vocabulary API
- Education
- Language Translation
- Knowledge Graph
- Lesson Content
- Assessment API
---
