---
anonymous_access: false
api_key_in: []
api_specs:
- filename: scite-ai-assistant-api-openapi.yml
  format: yaml
  label: Scite Assistant API
  slug: scite-ai-assistant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scite-ai/openapi/scite-ai-assistant-api-openapi.yml
- filename: scite-ai-authors-api-openapi.yml
  format: yaml
  label: Scite Authors API
  slug: scite-ai-authors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scite-ai/openapi/scite-ai-authors-api-openapi.yml
- filename: scite-ai-collections-api-openapi.yml
  format: yaml
  label: Scite Collections API
  slug: scite-ai-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scite-ai/openapi/scite-ai-collections-api-openapi.yml
- filename: scite-ai-evidence-api-openapi.yml
  format: yaml
  label: Scite Evidence API
  slug: scite-ai-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scite-ai/openapi/scite-ai-evidence-api-openapi.yml
- filename: scite-ai-funders-api-openapi.yml
  format: yaml
  label: Scite Funders API
  slug: scite-ai-funders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scite-ai/openapi/scite-ai-funders-api-openapi.yml
- filename: scite-ai-journal-api-openapi.yml
  format: yaml
  label: Scite Journal API
  slug: scite-ai-journal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scite-ai/openapi/scite-ai-journal-api-openapi.yml
- filename: scite-ai-paper-recommendations-api-openapi.yml
  format: yaml
  label: Scite Paper recommendations API
  slug: scite-ai-paper-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scite-ai/openapi/scite-ai-paper-recommendations-api-openapi.yml
- filename: scite-ai-papers-api-openapi.yml
  format: yaml
  label: Scite Papers API
  slug: scite-ai-papers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scite-ai/openapi/scite-ai-papers-api-openapi.yml
- filename: scite-ai-reference-check-api-openapi.yml
  format: yaml
  label: Scite Reference Check API
  slug: scite-ai-reference-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scite-ai/openapi/scite-ai-reference-check-api-openapi.yml
- filename: scite-ai-references-api-openapi.yml
  format: yaml
  label: Scite References API
  slug: scite-ai-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scite-ai/openapi/scite-ai-references-api-openapi.yml
- filename: scite-ai-search-api-openapi.yml
  format: yaml
  label: Scite Search API
  slug: scite-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scite-ai/openapi/scite-ai-search-api-openapi.yml
- filename: scite-ai-smart-citation-graph-api-openapi.yml
  format: yaml
  label: Scite Smart Citation Graph API
  slug: scite-ai-smart-citation-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scite-ai/openapi/scite-ai-smart-citation-graph-api-openapi.yml
- filename: scite-ai-tallies-api-openapi.yml
  format: yaml
  label: Scite Tallies API
  slug: scite-ai-tallies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scite-ai/openapi/scite-ai-tallies-api-openapi.yml
auth_types: []
description: Authentication methods for Scite API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Scite Authentication
name_suffix: Authentication
oauth_flows: []
overview: Scite declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Scite
provider_slug: scite-ai
scheme_count: 2
schemes:
- evidence: 'Add the key to the `Authorization` header:'
  header: Authorization
  how_to_obtain: Create a key in the API Console (https://scite.ai/users/me/api) and copy it.
  location: header
  name: API key
  type: http-bearer
- evidence: 'Exchange your credentials at the token endpoint:'
  header: Authorization
  how_to_obtain: Contact sales to receive a `client_id` and `client_secret`, then request an access token via the token endpoint using the client_credentials grant.
  location: header
  name: Enterprise credentials
  token_url: https://api.scite.ai/auth_token_users/token
  type: oauth2
slug: scite-ai-authentication
source_filename: scite-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.scite.ai/authentication.md
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.scite.ai/authentication.md\nsources:\n- https://docs.scite.ai/authentication.md\n- https://docs.scite.ai/quickstart.md\ndescription: Authentication methods for Scite API\nschemes:\n- type: http-bearer\n  name: API key\n  evidence: 'Add the key to the `Authorization` header:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in the API Console (https://scite.ai/users/me/api) and copy it.\n- type: oauth2\n  name: Enterprise credentials\n  evidence: 'Exchange your credentials at the token endpoint:'\n  location: header\n  header: Authorization\n  token_url: https://api.scite.ai/auth_token_users/token\n  how_to_obtain: Contact sales to receive a `client_id` and `client_secret`, then request an access token via the token endpoint using the client_credentials\n    grant.\ndocs: https://docs.scite.ai/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/scite-ai/authentication/scite-ai-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Research
- Literature
- Citations
- Analytics
- Platform
---
