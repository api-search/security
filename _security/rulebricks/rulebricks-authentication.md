---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rulebricks-assets-api-openapi.yml
  format: yaml
  label: Rulebricks Assets API
  slug: rulebricks-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rulebricks/openapi/rulebricks-assets-api-openapi.yml
- filename: rulebricks-contexts-api-openapi.yml
  format: yaml
  label: Rulebricks Contexts API
  slug: rulebricks-contexts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rulebricks/openapi/rulebricks-contexts-api-openapi.yml
- filename: rulebricks-decisions-api-openapi.yml
  format: yaml
  label: Rulebricks Decisions API
  slug: rulebricks-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rulebricks/openapi/rulebricks-decisions-api-openapi.yml
- filename: rulebricks-flows-api-openapi.yml
  format: yaml
  label: Rulebricks Flows API
  slug: rulebricks-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rulebricks/openapi/rulebricks-flows-api-openapi.yml
- filename: rulebricks-infrastructure-api-openapi.yml
  format: yaml
  label: Rulebricks Infrastructure API
  slug: rulebricks-infrastructure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rulebricks/openapi/rulebricks-infrastructure-api-openapi.yml
- filename: rulebricks-objects-api-openapi.yml
  format: yaml
  label: Rulebricks Objects API
  slug: rulebricks-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rulebricks/openapi/rulebricks-objects-api-openapi.yml
- filename: rulebricks-rules-api-openapi.yml
  format: yaml
  label: Rulebricks Rules API
  slug: rulebricks-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rulebricks/openapi/rulebricks-rules-api-openapi.yml
- filename: rulebricks-tests-api-openapi.yml
  format: yaml
  label: Rulebricks Tests API
  slug: rulebricks-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rulebricks/openapi/rulebricks-tests-api-openapi.yml
- filename: rulebricks-users-api-openapi.yml
  format: yaml
  label: Rulebricks Users API
  slug: rulebricks-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rulebricks/openapi/rulebricks-users-api-openapi.yml
- filename: rulebricks-values-api-openapi.yml
  format: yaml
  label: Rulebricks Values API
  slug: rulebricks-values-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rulebricks/openapi/rulebricks-values-api-openapi.yml
auth_types: []
description: Token Passthrough authentication mode
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Rulebricks Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rulebricks declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Rulebricks
provider_slug: rulebricks
scheme_count: 1
schemes:
- evidence: If passthrough is enabled, the middleware extracts the token from a configurable header.
  header: Authorization
  how_to_obtain: Configured via Helm chart values (global.externalAuth.enabled, global.externalAuth.header, etc.)
  location: header
  name: Token Passthrough
  type: http-bearer
slug: rulebricks-authentication
source_filename: rulebricks-authentication.yml
source_heading: Authentication Profile
source_url: https://rulebricks.com/docs/private-deployment/authentication
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://rulebricks.com/docs/private-deployment/authentication\nsources:\n- https://rulebricks.com/docs/private-deployment/authentication\n- https://docs.rulebricks.com/docs/private-deployment/authentication\n- https://docs.rulebricks.com/docs/private-deployment/authentication/claim-mapping\n- https://docs.rulebricks.com/docs/private-deployment/authentication/token-passthrough\ndescription: Token Passthrough authentication mode\nschemes:\n- type: http-bearer\n  name: Token Passthrough\n  evidence: If passthrough is enabled, the middleware extracts the token from a configurable header.\n  location: header\n  header: Authorization\n  how_to_obtain: Configured via Helm chart values (global.externalAuth.enabled, global.externalAuth.header, etc.)\ndocs: https://rulebricks.com/docs/private-deployment/authentication\n"
source_yaml_url: https://artifacts.apis.io/rulebricks/authentication/rulebricks-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Business Rules
- Decision Engine
- Decision Tables
- Rules Engine
- Workflow Automation
- Low-Code
- Artificial Intelligence
---
