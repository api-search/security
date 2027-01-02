---
anonymous_access: false
api_key_in: []
api_specs:
- filename: filecheck-io-connectors-api-openapi.yml
  format: yaml
  label: Filecheck Connectors API
  slug: filecheck-io-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filecheck-io/openapi/filecheck-io-connectors-api-openapi.yml
- filename: filecheck-io-destinations-api-openapi.yml
  format: yaml
  label: Filecheck Destinations API
  slug: filecheck-io-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filecheck-io/openapi/filecheck-io-destinations-api-openapi.yml
- filename: filecheck-io-jobs-api-openapi.yml
  format: yaml
  label: Filecheck Jobs API
  slug: filecheck-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filecheck-io/openapi/filecheck-io-jobs-api-openapi.yml
- filename: filecheck-io-optimize-presets-api-openapi.yml
  format: yaml
  label: Filecheck Optimize presets API
  slug: filecheck-io-optimize-presets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filecheck-io/openapi/filecheck-io-optimize-presets-api-openapi.yml
- filename: filecheck-io-orders-api-openapi.yml
  format: yaml
  label: Filecheck Orders API
  slug: filecheck-io-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filecheck-io/openapi/filecheck-io-orders-api-openapi.yml
- filename: filecheck-io-products-api-openapi.yml
  format: yaml
  label: Filecheck Products API
  slug: filecheck-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filecheck-io/openapi/filecheck-io-products-api-openapi.yml
- filename: filecheck-io-profiles-api-openapi.yml
  format: yaml
  label: Filecheck Profiles API
  slug: filecheck-io-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filecheck-io/openapi/filecheck-io-profiles-api-openapi.yml
- filename: filecheck-io-rules-api-openapi.yml
  format: yaml
  label: Filecheck Rules API
  slug: filecheck-io-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filecheck-io/openapi/filecheck-io-rules-api-openapi.yml
- filename: filecheck-io-settings-api-openapi.yml
  format: yaml
  label: Filecheck Settings API
  slug: filecheck-io-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filecheck-io/openapi/filecheck-io-settings-api-openapi.yml
- filename: filecheck-io-uploads-api-openapi.yml
  format: yaml
  label: Filecheck Uploads API
  slug: filecheck-io-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filecheck-io/openapi/filecheck-io-uploads-api-openapi.yml
- filename: filecheck-io-webhooks-api-openapi.yml
  format: yaml
  label: Filecheck Webhooks API
  slug: filecheck-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filecheck-io/openapi/filecheck-io-webhooks-api-openapi.yml
- filename: filecheck-io-workflows-api-openapi.yml
  format: yaml
  label: Filecheck Workflows API
  slug: filecheck-io-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filecheck-io/openapi/filecheck-io-workflows-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Filecheck Authentication
name_suffix: Authentication
oauth_flows: []
overview: Filecheck secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Filecheck
provider_slug: filecheck-io
scheme_count: 1
schemes:
- description: 'Your secret key as a bearer token, e.g. `Authorization: Bearer sk_live_…`. Secret keys are server-side only.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/filecheck-io-openapi.yml
  type: http
slug: filecheck-io-authentication
source_filename: filecheck-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- openapi/filecheck-io-openapi.yml\n- https://filecheck.io/docs/api-reference/authentication\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Your secret key as a bearer token, e.g. `Authorization: Bearer sk_live_…`. Secret keys are server-side only.'\n  sources:\n  - openapi/filecheck-io-openapi.yml\ndocs: https://filecheck.io/docs/api-reference/authentication\nkey_types:\n- name: publishable\n  prefixes:\n  - pk_live_\n  - pk_test_\n  where: browser (initializes the Element)\n- name: secret\n  prefixes:\n  - sk_live_\n  - sk_test_\n  where: server-side only; bearer token for the REST API and hosted MCP\nagent_id: agt_… optional, scopes the Element to a sub-tenant or store\nmcp_oauth:\n  protected_resource: https://api.filecheck.io/.well-known/oauth-protected-resource\n  authorization_servers:\n  - https://api.filecheck.io\n  scopes_supported:\n  - api\n  note: Signing\
  \ in creates a secret key for the app on the account.\n"
source_yaml_url: https://artifacts.apis.io/filecheck-io/authentication/filecheck-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Printing
- Preflight
- PDF
- File Validation
- E-Commerce
- MCP
- Web-to-Print
---
