---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tryform-io-ephemeral-forms-api-openapi.yml
  format: yaml
  label: TryForm Ephemeral Forms API
  slug: tryform-io-ephemeral-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryform-io/openapi/tryform-io-ephemeral-forms-api-openapi.yml
- filename: tryform-io-forms-api-openapi.yml
  format: yaml
  label: TryForm Forms API
  slug: tryform-io-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryform-io/openapi/tryform-io-forms-api-openapi.yml
- filename: tryform-io-meta-api-openapi.yml
  format: yaml
  label: TryForm Meta API
  slug: tryform-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryform-io/openapi/tryform-io-meta-api-openapi.yml
- filename: tryform-io-submissions-api-openapi.yml
  format: yaml
  label: TryForm Submissions API
  slug: tryform-io-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryform-io/openapi/tryform-io-submissions-api-openapi.yml
- filename: tryform-io-webhooks-api-openapi.yml
  format: yaml
  label: TryForm Webhooks API
  slug: tryform-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryform-io/openapi/tryform-io-webhooks-api-openapi.yml
- filename: tryform-io-workspace-api-openapi.yml
  format: yaml
  label: TryForm Workspace API
  slug: tryform-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryform-io/openapi/tryform-io-workspace-api-openapi.yml
auth_types: []
description: Authentication methods for TryForm API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TryForm Authentication
name_suffix: Authentication
oauth_flows: []
overview: TryForm declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: TryForm
provider_slug: tryform-io
scheme_count: 1
schemes:
- evidence: 'Send it as a Bearer token:'
  header: Authorization
  how_to_obtain: Generate a new key in the workspace sidebar under API keys, then copy the secret (starts with tf_live_).
  location: header
  name: API Key
  type: http-bearer
slug: tryform-io-authentication
source_filename: tryform-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.tryform.io/developers/api-keys
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.tryform.io/developers/api-keys\nsources:\n- https://docs.tryform.io/developers/api-keys\n- https://docs.tryform.io/guides/quickstart\ndescription: Authentication methods for TryForm API\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Send it as a Bearer token:'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a new key in the workspace sidebar under API keys, then copy the secret (starts with tf_live_).\ndocs: https://docs.tryform.io/developers/api-keys\n"
source_yaml_url: https://artifacts.apis.io/tryform-io/authentication/tryform-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Forms
- Software-as-a-Service
- No-Code
- Integration
---
