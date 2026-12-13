---
anonymous_access: false
api_key_in: []
api_specs:
- filename: slashforms-ai-check-ins-api-openapi.yml
  format: yaml
  label: SlashForms Check Ins API
  slug: slashforms-ai-check-ins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashforms-ai/openapi/slashforms-ai-check-ins-api-openapi.yml
- filename: slashforms-ai-documents-api-openapi.yml
  format: yaml
  label: SlashForms Documents API
  slug: slashforms-ai-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashforms-ai/openapi/slashforms-ai-documents-api-openapi.yml
- filename: slashforms-ai-events-api-openapi.yml
  format: yaml
  label: SlashForms Events API
  slug: slashforms-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashforms-ai/openapi/slashforms-ai-events-api-openapi.yml
- filename: slashforms-ai-exports-api-openapi.yml
  format: yaml
  label: SlashForms Exports API
  slug: slashforms-ai-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashforms-ai/openapi/slashforms-ai-exports-api-openapi.yml
- filename: slashforms-ai-form-specs-api-openapi.yml
  format: yaml
  label: SlashForms Form Specs API
  slug: slashforms-ai-form-specs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashforms-ai/openapi/slashforms-ai-form-specs-api-openapi.yml
- filename: slashforms-ai-forms-api-openapi.yml
  format: yaml
  label: SlashForms Forms API
  slug: slashforms-ai-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashforms-ai/openapi/slashforms-ai-forms-api-openapi.yml
- filename: slashforms-ai-pages-api-openapi.yml
  format: yaml
  label: SlashForms Pages API
  slug: slashforms-ai-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashforms-ai/openapi/slashforms-ai-pages-api-openapi.yml
- filename: slashforms-ai-path-mounts-api-openapi.yml
  format: yaml
  label: SlashForms Path Mounts API
  slug: slashforms-ai-path-mounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashforms-ai/openapi/slashforms-ai-path-mounts-api-openapi.yml
- filename: slashforms-ai-submissions-api-openapi.yml
  format: yaml
  label: SlashForms Submissions API
  slug: slashforms-ai-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashforms-ai/openapi/slashforms-ai-submissions-api-openapi.yml
- filename: slashforms-ai-webhooks-api-openapi.yml
  format: yaml
  label: SlashForms Webhooks API
  slug: slashforms-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashforms-ai/openapi/slashforms-ai-webhooks-api-openapi.yml
auth_types: []
description: Authentication schemes for SlashForms API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SlashForms Authentication
name_suffix: Authentication
oauth_flows: []
overview: SlashForms declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SlashForms
provider_slug: slashforms-ai
scheme_count: 1
schemes:
- evidence: Every request to the SlashForms API is authenticated with a scoped, secret API key sent as a bearer token.
  header: Authorization
  how_to_obtain: Create an API key in the dashboard (Account › Developers) – the key is shown once and prefixed with sf_live_.
  location: header
  name: Bearer
  type: http-bearer
slug: slashforms-ai-authentication
source_filename: slashforms-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://slashforms.ai/docs/authentication
source_yaml: "generated: '2026-12-09'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://slashforms.ai/docs/authentication\nsources:\n- https://slashforms.ai/docs/authentication\n- https://slashforms.ai/docs/quickstart\ndescription: Authentication schemes for SlashForms API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Every request to the SlashForms API is authenticated with a scoped, secret API key sent as a bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the dashboard (Account › Developers) – the key is shown once and prefixed with sf_live_.\ndocs: https://slashforms.ai/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/slashforms-ai/authentication/slashforms-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- No-Code
- Forms
- Lead Generation
- Booking
---
