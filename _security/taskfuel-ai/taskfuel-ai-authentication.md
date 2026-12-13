---
anonymous_access: false
api_key_in: []
api_specs:
- filename: taskfuel-ai-account-api-openapi.yml
  format: yaml
  label: TaskFuel Account API
  slug: taskfuel-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskfuel-ai/openapi/taskfuel-ai-account-api-openapi.yml
- filename: taskfuel-ai-calls-api-openapi.yml
  format: yaml
  label: TaskFuel Calls API
  slug: taskfuel-ai-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskfuel-ai/openapi/taskfuel-ai-calls-api-openapi.yml
- filename: taskfuel-ai-connection-api-openapi.yml
  format: yaml
  label: TaskFuel Connection API
  slug: taskfuel-ai-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskfuel-ai/openapi/taskfuel-ai-connection-api-openapi.yml
- filename: taskfuel-ai-discovery-api-openapi.yml
  format: yaml
  label: TaskFuel Discovery API
  slug: taskfuel-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskfuel-ai/openapi/taskfuel-ai-discovery-api-openapi.yml
- filename: taskfuel-ai-feedback-api-openapi.yml
  format: yaml
  label: TaskFuel Feedback API
  slug: taskfuel-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskfuel-ai/openapi/taskfuel-ai-feedback-api-openapi.yml
- filename: taskfuel-ai-operations-api-openapi.yml
  format: yaml
  label: TaskFuel Operations API
  slug: taskfuel-ai-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskfuel-ai/openapi/taskfuel-ai-operations-api-openapi.yml
- filename: taskfuel-ai-setup-api-openapi.yml
  format: yaml
  label: TaskFuel Setup API
  slug: taskfuel-ai-setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskfuel-ai/openapi/taskfuel-ai-setup-api-openapi.yml
auth_types: []
description: TaskFuel authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TaskFuel Authentication
name_suffix: Authentication
oauth_flows: []
overview: TaskFuel declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: TaskFuel
provider_slug: taskfuel-ai
scheme_count: 1
schemes:
- evidence: 'A client that cannot sign in with a browser can instead send an sk-402- API key as Authorization: Bearer . The user creates one at https://app.taskfuel.ai/keys .'
  header: Authorization
  how_to_obtain: User creates an API key at https://app.taskfuel.ai/keys and uses it as a Bearer token in the Authorization header.
  location: header
  name: Bearer
  type: http-bearer
slug: taskfuel-ai-authentication
source_filename: taskfuel-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://app.taskfuel.ai/setup.md
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://app.taskfuel.ai/setup.md\nsources:\n- https://app.taskfuel.ai/setup.md\n- https://taskfuel.ai/docs/setup/\n- https://taskfuel.ai/docs/setup-cli/\n- https://taskfuel.ai/docs/setup-mcp/\ndescription: TaskFuel authentication\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'A client that cannot sign in with a browser can instead send an sk-402- API key as Authorization: Bearer . The user creates one at\n    https://app.taskfuel.ai/keys .'\n  location: header\n  header: Authorization\n  how_to_obtain: User creates an API key at https://app.taskfuel.ai/keys and uses it as a Bearer token in the Authorization header.\nnote: No OAuth2, apiKey, http-basic, jwt, hmac, mtls, or other schemes are documented.\ndocs: https://app.taskfuel.ai/setup.md\n"
source_yaml_url: https://artifacts.apis.io/taskfuel-ai/authentication/taskfuel-ai-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Payments
- Tools
- Integration
- Platform
- Company
---
