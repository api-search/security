---
anonymous_access: false
api_key_in: []
api_specs:
- filename: potto-app-journeys-api-openapi.yml
  format: yaml
  label: Potto Journeys API
  slug: potto-app-journeys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-journeys-api-openapi.yml
- filename: potto-app-learnables-api-openapi.yml
  format: yaml
  label: Potto Learnables API
  slug: potto-app-learnables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-learnables-api-openapi.yml
- filename: potto-app-learning-api-openapi.yml
  format: yaml
  label: Potto Learning API
  slug: potto-app-learning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-learning-api-openapi.yml
- filename: potto-app-lessons-api-openapi.yml
  format: yaml
  label: Potto Lessons API
  slug: potto-app-lessons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-lessons-api-openapi.yml
- filename: potto-app-potto-japan-agent-api-api-openapi.yml
  format: yaml
  label: Potto Potto Japan Agent API
  slug: potto-app-potto-japan-agent-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-potto-japan-agent-api-api-openapi.yml
- filename: potto-app-worlds-api-openapi.yml
  format: yaml
  label: Potto Worlds API
  slug: potto-app-worlds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-worlds-api-openapi.yml
auth_types: []
description: Authentication schemes for Potto API
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Potto Authentication
name_suffix: Authentication
oauth_flows: []
overview: Potto declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Potto
provider_slug: potto-app
scheme_count: 3
schemes:
- evidence: 'Send it as Authorization: Bearer potto_ak_… or X-API-Key ; every call debits your points.'
  header: Authorization
  how_to_obtain: 'Send it as Authorization: Bearer potto_ak_…'
  location: header
  name: Bearer token
  type: http-bearer
- evidence: 'Send it as Authorization: Bearer potto_ak_… or X-API-Key ; every call debits your points.'
  header: X-API-Key
  how_to_obtain: Send it as X-API-Key header
  location: header
  name: API Key
  type: apiKey
- evidence: OAuth connection An assistant like Claude asks a person for permission on a Potto consent page.
  how_to_obtain: An assistant like Claude asks a person for permission on a Potto consent page.
  name: OAuth connection
  type: oauth2
slug: potto-app-authentication
source_filename: potto-app-authentication.yml
source_heading: Authentication Profile
source_url: https://potto.app/developers/
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://potto.app/developers/\nsources:\n- https://potto.app/developers/\ndescription: Authentication schemes for Potto API\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'Send it as Authorization: Bearer potto_ak_… or X-API-Key ; every call debits your points.'\n  location: header\n  header: Authorization\n  how_to_obtain: 'Send it as Authorization: Bearer potto_ak_…'\n- type: apiKey\n  name: API Key\n  evidence: 'Send it as Authorization: Bearer potto_ak_… or X-API-Key ; every call debits your points.'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Send it as X-API-Key header\n- type: oauth2\n  name: OAuth connection\n  evidence: OAuth connection An assistant like Claude asks a person for permission on a Potto consent page.\n  how_to_obtain: An assistant like Claude asks a person for permission on a Potto consent page.\ndocs: https://potto.app/developers/\n"
source_yaml_url: https://artifacts.apis.io/potto-app/authentication/potto-app-authentication.yml
summary_line: 3 schemes
tags:
- Language Learning
- Japanese
- Education
- Mobile App
- Culture
---
