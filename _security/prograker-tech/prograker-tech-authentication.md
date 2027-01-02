---
anonymous_access: false
api_key_in: []
api_specs:
- filename: prograker-tech-account-api-openapi.yml
  format: yaml
  label: Hooman Account API
  slug: prograker-tech-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-account-api-openapi.yml
- filename: prograker-tech-catalog-api-openapi.yml
  format: yaml
  label: Hooman Catalog API
  slug: prograker-tech-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-catalog-api-openapi.yml
- filename: prograker-tech-clay-company-enrichment-api-openapi.yml
  format: yaml
  label: Hooman Clay Company Enrichment API
  slug: prograker-tech-clay-company-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-clay-company-enrichment-api-openapi.yml
- filename: prograker-tech-exec-api-openapi.yml
  format: yaml
  label: Hooman Exec API
  slug: prograker-tech-exec-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-exec-api-openapi.yml
- filename: prograker-tech-orders-api-openapi.yml
  format: yaml
  label: Hooman Orders API
  slug: prograker-tech-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-orders-api-openapi.yml
- filename: prograker-tech-signal-sourcing-api-openapi.yml
  format: yaml
  label: Hooman Signal Sourcing API
  slug: prograker-tech-signal-sourcing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-signal-sourcing-api-openapi.yml
- filename: prograker-tech-snapshots-api-openapi.yml
  format: yaml
  label: Hooman Snapshots API
  slug: prograker-tech-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-snapshots-api-openapi.yml
- filename: prograker-tech-ssh-keys-api-openapi.yml
  format: yaml
  label: Hooman ssh keys API
  slug: prograker-tech-ssh-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-ssh-keys-api-openapi.yml
- filename: prograker-tech-system-api-openapi.yml
  format: yaml
  label: Hooman System API
  slug: prograker-tech-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-system-api-openapi.yml
- filename: prograker-tech-vps-api-openapi.yml
  format: yaml
  label: Hooman Vps API
  slug: prograker-tech-vps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-vps-api-openapi.yml
- filename: prograker-tech-webhooks-api-openapi.yml
  format: yaml
  label: Hooman Webhooks API
  slug: prograker-tech-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Hooman Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hooman secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Hooman
provider_slug: prograker-tech
scheme_count: 1
schemes:
- description: API token from https://my.prograker.tech/tokens (starts with pgk_)
  name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/my-prograker-tech-openapi.json
  type: http
slug: prograker-tech-authentication
source_filename: prograker-tech-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: derived\nsource: openapi/my-prograker-tech-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  description: API token from https://my.prograker.tech/tokens (starts with pgk_)\n  sources:\n  - openapi/my-prograker-tech-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/prograker-tech/authentication/prograker-tech-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- VPS
- CloudHosting
- SouthAfrica
- AIIntegration
---
