---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: percher-app-abuse-api-openapi.yml
  format: yaml
  label: Percher Abuse API
  slug: percher-app-abuse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/percher-app/openapi/percher-app-abuse-api-openapi.yml
- filename: percher-app-account-api-openapi.yml
  format: yaml
  label: Percher Account API
  slug: percher-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/percher-app/openapi/percher-app-account-api-openapi.yml
- filename: percher-app-admin-api-openapi.yml
  format: yaml
  label: Percher Admin API
  slug: percher-app-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/percher-app/openapi/percher-app-admin-api-openapi.yml
- filename: percher-app-alerts-api-openapi.yml
  format: yaml
  label: Percher Alerts API
  slug: percher-app-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/percher-app/openapi/percher-app-alerts-api-openapi.yml
- filename: percher-app-apps-api-openapi.yml
  format: yaml
  label: Percher Apps API
  slug: percher-app-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/percher-app/openapi/percher-app-apps-api-openapi.yml
- filename: percher-app-auth-api-openapi.yml
  format: yaml
  label: Percher Auth API
  slug: percher-app-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/percher-app/openapi/percher-app-auth-api-openapi.yml
- filename: percher-app-catalog-api-openapi.yml
  format: yaml
  label: Percher Catalog API
  slug: percher-app-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/percher-app/openapi/percher-app-catalog-api-openapi.yml
- filename: percher-app-crash-reports-api-openapi.yml
  format: yaml
  label: Percher Crash Reports API
  slug: percher-app-crash-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/percher-app/openapi/percher-app-crash-reports-api-openapi.yml
- filename: percher-app-data-api-openapi.yml
  format: yaml
  label: Percher Data API
  slug: percher-app-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/percher-app/openapi/percher-app-data-api-openapi.yml
- filename: percher-app-deploys-api-openapi.yml
  format: yaml
  label: Percher Deploys API
  slug: percher-app-deploys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/percher-app/openapi/percher-app-deploys-api-openapi.yml
- filename: percher-app-diagnostics-api-openapi.yml
  format: yaml
  label: Percher Diagnostics API
  slug: percher-app-diagnostics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/percher-app/openapi/percher-app-diagnostics-api-openapi.yml
- filename: percher-app-domains-api-openapi.yml
  format: yaml
  label: Percher Domains API
  slug: percher-app-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/percher-app/openapi/percher-app-domains-api-openapi.yml
- filename: percher-app-environment-api-openapi.yml
  format: yaml
  label: Percher Environment API
  slug: percher-app-environment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/percher-app/openapi/percher-app-environment-api-openapi.yml
- filename: percher-app-export-api-openapi.yml
  format: yaml
  label: Percher Export API
  slug: percher-app-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/percher-app/openapi/percher-app-export-api-openapi.yml
- filename: percher-app-internal-api-openapi.yml
  format: yaml
  label: Percher Internal API
  slug: percher-app-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/percher-app/openapi/percher-app-internal-api-openapi.yml
- filename: percher-app-jobs-api-openapi.yml
  format: yaml
  label: Percher Jobs API
  slug: percher-app-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/percher-app/openapi/percher-app-jobs-api-openapi.yml
- filename: percher-app-logs-api-openapi.yml
  format: yaml
  label: Percher Logs API
  slug: percher-app-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/percher-app/openapi/percher-app-logs-api-openapi.yml
- filename: percher-app-restore-api-openapi.yml
  format: yaml
  label: Percher Restore API
  slug: percher-app-restore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/percher-app/openapi/percher-app-restore-api-openapi.yml
- filename: percher-app-source-reviews-api-openapi.yml
  format: yaml
  label: Percher Source reviews API
  slug: percher-app-source-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/percher-app/openapi/percher-app-source-reviews-api-openapi.yml
- filename: percher-app-support-api-openapi.yml
  format: yaml
  label: Percher Support API
  slug: percher-app-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/percher-app/openapi/percher-app-support-api-openapi.yml
- filename: percher-app-system-api-openapi.yml
  format: yaml
  label: Percher System API
  slug: percher-app-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/percher-app/openapi/percher-app-system-api-openapi.yml
- filename: percher-app-versions-api-openapi.yml
  format: yaml
  label: Percher Versions API
  slug: percher-app-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/percher-app/openapi/percher-app-versions-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Percher Authentication
name_suffix: Authentication
oauth_flows: []
overview: Percher secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Percher
provider_slug: percher-app
scheme_count: 2
schemes:
- bearerFormat: pce_<43 base64url characters>
  description: Separate preparation capability. An account API/OAuth token or operation ID is not a preparation credential.
  name: exportPreparation
  scheme: bearer
  sources:
  - openapi/percher-app-openapi.json
  type: http
- description: Internal service secret
  in: header
  name: internalSecret
  parameter: X-Internal-Secret
  sources:
  - openapi/percher-app-openapi.json
  type: apiKey
slug: percher-app-authentication
source_filename: percher-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: derived\nsource: openapi/percher-app-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: exportPreparation\n  type: http\n  scheme: bearer\n  bearerFormat: pce_<43 base64url characters>\n  description: Separate preparation capability. An account API/OAuth token or operation ID is\n    not a preparation credential.\n  sources:\n  - openapi/percher-app-openapi.json\n- name: internalSecret\n  type: apiKey\n  in: header\n  parameter: X-Internal-Secret\n  description: Internal service secret\n  sources:\n  - openapi/percher-app-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/percher-app/authentication/percher-app-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Artificial Intelligence
- Hosting
- App Platform
- Developer Tools
- Personal Apps
---
