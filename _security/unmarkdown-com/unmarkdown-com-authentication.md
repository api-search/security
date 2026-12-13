---
anonymous_access: false
api_key_in: []
api_specs:
- filename: unmarkdown-com-convert-api-openapi.yml
  format: yaml
  label: Unmarkdown Convert API
  slug: unmarkdown-com-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unmarkdown-com/openapi/unmarkdown-com-convert-api-openapi.yml
- filename: unmarkdown-com-demo-api-openapi.yml
  format: yaml
  label: Unmarkdown Demo API
  slug: unmarkdown-com-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unmarkdown-com/openapi/unmarkdown-com-demo-api-openapi.yml
- filename: unmarkdown-com-documents-api-openapi.yml
  format: yaml
  label: Unmarkdown Documents API
  slug: unmarkdown-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unmarkdown-com/openapi/unmarkdown-com-documents-api-openapi.yml
- filename: unmarkdown-com-templates-api-openapi.yml
  format: yaml
  label: Unmarkdown Templates API
  slug: unmarkdown-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unmarkdown-com/openapi/unmarkdown-com-templates-api-openapi.yml
- filename: unmarkdown-com-usage-api-openapi.yml
  format: yaml
  label: Unmarkdown Usage API
  slug: unmarkdown-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unmarkdown-com/openapi/unmarkdown-com-usage-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Unmarkdown Authentication
name_suffix: Authentication
oauth_flows: []
overview: Unmarkdown secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Unmarkdown
provider_slug: unmarkdown-com
scheme_count: 1
schemes:
- description: API key with um_ prefix. Create keys in Settings > API tab.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/unmarkdown-com-openapi.json
  type: http
slug: unmarkdown-com-authentication
source_filename: unmarkdown-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/unmarkdown-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: API key with um_ prefix. Create keys in Settings > API tab.\n  sources:\n  - openapi/unmarkdown-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/unmarkdown-com/authentication/unmarkdown-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Markdown
- Publishing
- Templates
- Developers
- Document Formatting
- Destination
---
