---
anonymous_access: false
api_key_in: []
api_specs:
- filename: monterra-auth-api-openapi.yml
  format: yaml
  label: Monterra Auth API
  slug: monterra-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-auth-api-openapi.yml
- filename: monterra-baserow-api-openapi.yml
  format: yaml
  label: Monterra Baserow API
  slug: monterra-baserow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-baserow-api-openapi.yml
- filename: monterra-bridge-api-openapi.yml
  format: yaml
  label: Monterra Bridge API
  slug: monterra-bridge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-bridge-api-openapi.yml
- filename: monterra-drafting-api-openapi.yml
  format: yaml
  label: Monterra Drafting API
  slug: monterra-drafting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-drafting-api-openapi.yml
- filename: monterra-email-api-openapi.yml
  format: yaml
  label: Monterra Email API
  slug: monterra-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-email-api-openapi.yml
- filename: monterra-engineers-api-openapi.yml
  format: yaml
  label: Monterra Engineers API
  slug: monterra-engineers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-engineers-api-openapi.yml
- filename: monterra-health-api-openapi.yml
  format: yaml
  label: Monterra Health API
  slug: monterra-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-health-api-openapi.yml
- filename: monterra-intake-api-openapi.yml
  format: yaml
  label: Monterra Intake API
  slug: monterra-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-intake-api-openapi.yml
- filename: monterra-kodu-api-api-openapi.yml
  format: yaml
  label: Monterra Kodu API
  slug: monterra-kodu-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-kodu-api-api-openapi.yml
- filename: monterra-licensure-api-openapi.yml
  format: yaml
  label: Monterra Licensure API
  slug: monterra-licensure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-licensure-api-openapi.yml
- filename: monterra-projects-api-openapi.yml
  format: yaml
  label: Monterra Projects API
  slug: monterra-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-projects-api-openapi.yml
- filename: monterra-slack-api-openapi.yml
  format: yaml
  label: Monterra Slack API
  slug: monterra-slack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-slack-api-openapi.yml
auth_types: []
description: Monterra API uses API tokens passed in a custom header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Monterra Authentication
name_suffix: Authentication
oauth_flows: []
overview: Monterra declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Monterra
provider_slug: monterra
scheme_count: 1
schemes:
- evidence: Pass the token in the `x-api-token` request header on every call.
  header: x-api-token
  how_to_obtain: Generate a token via the /tokens-control page in the Monterra UI.
  location: header
  name: API Token
  type: apiKey
slug: monterra-authentication
source_filename: monterra-authentication.yml
source_heading: Authentication Profile
source_url: https://help.monterra.ai/articles/8202680-using-the-monterra-api-with-api-tokens.md
source_yaml: "generated: '2026-12-16'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://help.monterra.ai/articles/8202680-using-the-monterra-api-with-api-tokens.md\nsources:\n- https://help.monterra.ai/articles/8202680-using-the-monterra-api-with-api-tokens.md\ndescription: Monterra API uses API tokens passed in a custom header.\nschemes:\n- type: apiKey\n  name: API Token\n  evidence: Pass the token in the `x-api-token` request header on every call.\n  location: header\n  header: x-api-token\n  how_to_obtain: Generate a token via the /tokens-control page in the Monterra UI.\ndocs: https://help.monterra.ai/articles/8202680-using-the-monterra-api-with-api-tokens.md\n"
source_yaml_url: https://artifacts.apis.io/monterra/authentication/monterra-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Engineering
- Platform
- Automation
---
