---
anonymous_access: false
api_key_in: []
api_specs:
- filename: taskhold-com-account-api-openapi.yml
  format: yaml
  label: taskhold-com Account API
  slug: taskhold-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhold-com/openapi/taskhold-com-account-api-openapi.yml
- filename: taskhold-com-events-api-openapi.yml
  format: yaml
  label: taskhold-com Events API
  slug: taskhold-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhold-com/openapi/taskhold-com-events-api-openapi.yml
- filename: taskhold-com-import-api-openapi.yml
  format: yaml
  label: taskhold-com Import API
  slug: taskhold-com-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhold-com/openapi/taskhold-com-import-api-openapi.yml
- filename: taskhold-com-labels-api-openapi.yml
  format: yaml
  label: taskhold-com Labels API
  slug: taskhold-com-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhold-com/openapi/taskhold-com-labels-api-openapi.yml
- filename: taskhold-com-live-api-openapi.yml
  format: yaml
  label: taskhold-com Live API
  slug: taskhold-com-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhold-com/openapi/taskhold-com-live-api-openapi.yml
- filename: taskhold-com-projects-api-openapi.yml
  format: yaml
  label: taskhold-com Projects API
  slug: taskhold-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhold-com/openapi/taskhold-com-projects-api-openapi.yml
- filename: taskhold-com-repeats-api-openapi.yml
  format: yaml
  label: taskhold-com Repeats API
  slug: taskhold-com-repeats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhold-com/openapi/taskhold-com-repeats-api-openapi.yml
- filename: taskhold-com-summary-api-openapi.yml
  format: yaml
  label: taskhold-com Summary API
  slug: taskhold-com-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhold-com/openapi/taskhold-com-summary-api-openapi.yml
- filename: taskhold-com-tasks-api-openapi.yml
  format: yaml
  label: taskhold-com Tasks API
  slug: taskhold-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhold-com/openapi/taskhold-com-tasks-api-openapi.yml
auth_types: []
description: Authentication methods as described in Taskhold documentation.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: taskhold-com Authentication
name_suffix: Authentication
oauth_flows: []
overview: taskhold-com declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: taskhold-com
provider_slug: taskhold-com
scheme_count: 1
schemes:
- evidence: Replace API_KEY with a key that starts with atd_sk_.
  header: Authorization
  how_to_obtain: Generate an API key in Settings; the key starts with atd_sk_ and is provided via a setup URL or directly in Settings.
  location: header
  name: API Key
  type: apiKey
slug: taskhold-com-authentication
source_filename: taskhold-com-authentication.yml
source_heading: Authentication Profile
source_url: https://taskhold.com/docs/quickstart
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://taskhold.com/docs/quickstart\nsources:\n- https://taskhold.com/docs/quickstart\n- https://taskhold.com/docs/glossary\n- https://taskhold.com/docs/quickstart.md\ndescription: Authentication methods as described in Taskhold documentation.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Replace API_KEY with a key that starts with atd_sk_.\n  location: header\n  header: Authorization\n  how_to_obtain: Generate an API key in Settings; the key starts with atd_sk_ and is provided via a setup URL or directly in Settings.\nnote: No OAuth2, HTTP Bearer, HTTP Basic, JWT, HMAC, mTLS, or other schemes are documented on the provided pages.\ndocs: https://taskhold.com/docs/quickstart\n"
source_yaml_url: https://artifacts.apis.io/taskhold-com/authentication/taskhold-com-authentication.yml
summary_line: 1 scheme
tags:
- AI Coding Agents
- MCP
- Developer Tools
---
