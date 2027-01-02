---
anonymous_access: false
api_key_in: []
api_specs:
- filename: supercheck-io-ai-sre-api-openapi.yml
  format: yaml
  label: Supercheck AI SRE API
  slug: supercheck-io-ai-sre-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-ai-sre-api-openapi.yml
- filename: supercheck-io-alerts-api-openapi.yml
  format: yaml
  label: Supercheck Alerts API
  slug: supercheck-io-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-alerts-api-openapi.yml
- filename: supercheck-io-audit-api-openapi.yml
  format: yaml
  label: Supercheck Audit API
  slug: supercheck-io-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-audit-api-openapi.yml
- filename: supercheck-io-authentication-api-openapi.yml
  format: yaml
  label: Supercheck Authentication API
  slug: supercheck-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-authentication-api-openapi.yml
- filename: supercheck-io-jobs-api-openapi.yml
  format: yaml
  label: Supercheck Jobs API
  slug: supercheck-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-jobs-api-openapi.yml
- filename: supercheck-io-monitors-api-openapi.yml
  format: yaml
  label: Supercheck Monitors API
  slug: supercheck-io-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-monitors-api-openapi.yml
- filename: supercheck-io-notifications-api-openapi.yml
  format: yaml
  label: Supercheck Notifications API
  slug: supercheck-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-notifications-api-openapi.yml
- filename: supercheck-io-organizations-api-openapi.yml
  format: yaml
  label: Supercheck Organizations API
  slug: supercheck-io-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-organizations-api-openapi.yml
- filename: supercheck-io-requirements-api-openapi.yml
  format: yaml
  label: Supercheck Requirements API
  slug: supercheck-io-requirements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-requirements-api-openapi.yml
- filename: supercheck-io-runs-api-openapi.yml
  format: yaml
  label: Supercheck Runs API
  slug: supercheck-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-runs-api-openapi.yml
- filename: supercheck-io-status-pages-api-openapi.yml
  format: yaml
  label: Supercheck Status Pages API
  slug: supercheck-io-status-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-status-pages-api-openapi.yml
- filename: supercheck-io-system-api-openapi.yml
  format: yaml
  label: Supercheck System API
  slug: supercheck-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-system-api-openapi.yml
- filename: supercheck-io-tags-api-openapi.yml
  format: yaml
  label: Supercheck Tags API
  slug: supercheck-io-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-tags-api-openapi.yml
- filename: supercheck-io-tests-api-openapi.yml
  format: yaml
  label: Supercheck Tests API
  slug: supercheck-io-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-tests-api-openapi.yml
- filename: supercheck-io-trigger-keys-api-openapi.yml
  format: yaml
  label: Supercheck Trigger Keys API
  slug: supercheck-io-trigger-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-trigger-keys-api-openapi.yml
- filename: supercheck-io-variables-api-openapi.yml
  format: yaml
  label: Supercheck Variables API
  slug: supercheck-io-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercheck-io/openapi/supercheck-io-variables-api-openapi.yml
auth_types:
- http-bearer
description: Authentication methods for Supercheck API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Supercheck Authentication
name_suffix: Authentication
oauth_flows: []
overview: Supercheck secures its APIs with http-bearer across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Supercheck
provider_slug: supercheck-io
scheme_count: 1
schemes:
- evidence: Authenticate Supercheck API requests with a Bearer token.
  header: Authorization
  how_to_obtain: Create a CLI token via POST /api/cli-tokens or use a trigger key (sck_trigger_...). The token is returned in the "key" field of the creation response.
  location: header
  name: Bearer token
  type: http-bearer
slug: supercheck-io-authentication
source_filename: supercheck-io-authentication.yml
source_heading: Authentication Profile
source_url: https://supercheck.io/docs/api/authentication
source_yaml: "generated: '2026-12-31'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://supercheck.io/docs/api/authentication\nsources:\n- https://supercheck.io/docs/api/authentication\n- https://supercheck.io/docs/app/admin/two-factor\n- https://supercheck.io/docs/api/cli-tokens/listCliTokens\n- https://supercheck.io/docs/api/cli-tokens/getContext\ndescription: Authentication methods for Supercheck API\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: Authenticate Supercheck API requests with a Bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a CLI token via POST /api/cli-tokens or use a trigger key (sck_trigger_...). The token is returned in the \"key\" field\n    of the creation response.\ndocs: https://supercheck.io/docs/api/authentication\n"
source_yaml_url: https://artifacts.apis.io/supercheck-io/authentication/supercheck-io-authentication.yml
summary_line: http-bearer · 1 scheme
tags:
- Company
- OpenSource
- Testing
- Monitoring
- AI
---
