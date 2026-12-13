---
anonymous_access: false
api_key_in: []
api_specs:
- filename: factory-ai-authentication-api-openapi.yml
  format: yaml
  label: Factory Authentication API
  slug: factory-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factory-ai/openapi/factory-ai-authentication-api-openapi.yml
- filename: factory-ai-automations-api-openapi.yml
  format: yaml
  label: Factory Automations API
  slug: factory-ai-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factory-ai/openapi/factory-ai-automations-api-openapi.yml
- filename: factory-ai-computers-api-openapi.yml
  format: yaml
  label: Factory Computers API
  slug: factory-ai-computers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factory-ai/openapi/factory-ai-computers-api-openapi.yml
- filename: factory-ai-droid-api-openapi.yml
  format: yaml
  label: Factory Droid API
  slug: factory-ai-droid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factory-ai/openapi/factory-ai-droid-api-openapi.yml
- filename: factory-ai-environments-api-openapi.yml
  format: yaml
  label: Factory Environments API
  slug: factory-ai-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factory-ai/openapi/factory-ai-environments-api-openapi.yml
- filename: factory-ai-health-api-openapi.yml
  format: yaml
  label: Factory Health API
  slug: factory-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factory-ai/openapi/factory-ai-health-api-openapi.yml
- filename: factory-ai-integrations-api-openapi.yml
  format: yaml
  label: Factory Integrations API
  slug: factory-ai-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factory-ai/openapi/factory-ai-integrations-api-openapi.yml
- filename: factory-ai-machine-templates-api-openapi.yml
  format: yaml
  label: Factory Machine Templates API
  slug: factory-ai-machine-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factory-ai/openapi/factory-ai-machine-templates-api-openapi.yml
- filename: factory-ai-organization-api-openapi.yml
  format: yaml
  label: Factory Organization API
  slug: factory-ai-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factory-ai/openapi/factory-ai-organization-api-openapi.yml
- filename: factory-ai-readiness-reports-api-openapi.yml
  format: yaml
  label: Factory Readiness Reports API
  slug: factory-ai-readiness-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factory-ai/openapi/factory-ai-readiness-reports-api-openapi.yml
- filename: factory-ai-service-accounts-api-openapi.yml
  format: yaml
  label: Factory Service Accounts API
  slug: factory-ai-service-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factory-ai/openapi/factory-ai-service-accounts-api-openapi.yml
- filename: factory-ai-sessions-api-openapi.yml
  format: yaml
  label: Factory Sessions API
  slug: factory-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factory-ai/openapi/factory-ai-sessions-api-openapi.yml
- filename: factory-ai-wiki-api-openapi.yml
  format: yaml
  label: Factory Wiki API
  slug: factory-ai-wiki-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factory-ai/openapi/factory-ai-wiki-api-openapi.yml
auth_types: []
description: Factory API authenticates requests using a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Factory Authentication
name_suffix: Authentication
oauth_flows: []
overview: Factory declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Factory
provider_slug: factory-ai
scheme_count: 1
schemes:
- evidence: 'curl ''https://api.factory.ai/api/cli/org'' \  -H "Authorization: Bearer $FACTORY_BEARER_TOKEN"'
  header: Authorization
  location: header
  name: Bearer
  type: http-bearer
slug: factory-ai-authentication
source_filename: factory-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.factory.com/api-reference/authentication.md
source_yaml: "generated: '2026-12-09'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.factory.com/api-reference/authentication.md\nsources:\n- https://docs.factory.com/api-reference/authentication.md\n- https://docs.factory.com/droid-computers/commit-signing.md\n- https://docs.factory.com/factory-app/quickstart.md\n- https://docs.factory.com/droid-cli/quickstart.md\ndescription: Factory API authenticates requests using a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'curl ''https://api.factory.ai/api/cli/org'' \\  -H \"Authorization: Bearer $FACTORY_BEARER_TOKEN\"'\n  location: header\n  header: Authorization\ndocs: https://docs.factory.com/api-reference/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/factory-ai/authentication/factory-ai-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Agents
- Autonomous
- Developer Tools
- Software Engineering
- Code Generation
- DevOps
---
