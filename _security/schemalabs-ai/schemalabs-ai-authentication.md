---
anonymous_access: false
api_key_in: []
api_specs:
- filename: schemalabs-ai-openapi-generated.yml
  format: yaml
  label: SchemaLabs API
  slug: schemalabs-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schemalabs-ai/openapi/_ae-authored/schemalabs-ai-openapi-generated.yml
auth_types: []
description: API key used as a bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SchemaLabs Authentication
name_suffix: Authentication
oauth_flows: []
overview: SchemaLabs declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SchemaLabs
provider_slug: schemalabs-ai
scheme_count: 1
schemes:
- evidence: 'Every API request carries an org-scoped API key as a bearer token:


    ```http

    Authorization: Bearer <API key>

    ```'
  header: Authorization
  how_to_obtain: Keys are created on the platform's API page or with POST /v2/keys; the secret is shown once at creation.
  location: header
  name: Bearer
  type: http-bearer
slug: schemalabs-ai-authentication
source_filename: schemalabs-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.schemalabs.ai/authentication.md
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.schemalabs.ai/authentication.md\nsources:\n- https://docs.schemalabs.ai/authentication.md\n- https://docs.schemalabs.ai/api-reference/keys.md\n- https://docs.schemalabs.ai/quickstart.md\ndescription: API key used as a bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Every API request carries an org-scoped API key as a bearer token:\n\n\n    ```http\n\n    Authorization: Bearer <API key>\n\n    ```'\n  location: header\n  header: Authorization\n  how_to_obtain: Keys are created on the platform's API page or with POST /v2/keys; the secret is shown once at creation.\ndocs: https://docs.schemalabs.ai/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/schemalabs-ai/authentication/schemalabs-ai-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Data
- Platform
- Machine Learning
- Structured Data
- Company
---
