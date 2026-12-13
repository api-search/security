---
anonymous_access: false
api_key_in: []
api_specs:
- filename: artos-document-details-api-openapi.yml
  format: yaml
  label: Artos Document Details API
  slug: artos-document-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artos/openapi/artos-document-details-api-openapi.yml
- filename: artos-document-sets-api-openapi.yml
  format: yaml
  label: Artos Document Sets API
  slug: artos-document-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artos/openapi/artos-document-sets-api-openapi.yml
- filename: artos-documents-api-openapi.yml
  format: yaml
  label: Artos Documents API
  slug: artos-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artos/openapi/artos-documents-api-openapi.yml
- filename: artos-files-api-openapi.yml
  format: yaml
  label: Artos Files API
  slug: artos-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artos/openapi/artos-files-api-openapi.yml
- filename: artos-outlines-api-openapi.yml
  format: yaml
  label: Artos Outlines API
  slug: artos-outlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artos/openapi/artos-outlines-api-openapi.yml
- filename: artos-templates-api-openapi.yml
  format: yaml
  label: Artos Templates API
  slug: artos-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artos/openapi/artos-templates-api-openapi.yml
auth_types: []
description: Authentication schemes for Artos API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Artos Authentication
name_suffix: Authentication
oauth_flows: []
overview: Artos declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Artos
provider_slug: artos
scheme_count: 1
schemes:
- evidence: 'Artos API requests use an Okta-issued access-token JWT. Include the token as a Bearer token:'
  header: Authorization
  how_to_obtain: Sign in through your organization's Okta application and request an access token for the Artos API.
  location: header
  name: Okta access-token JWT
  type: http-bearer
slug: artos-authentication
source_filename: artos-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.artosai.com/api-reference/authentication.md
source_yaml: "generated: '2026-12-09'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.artosai.com/api-reference/authentication.md\nsources:\n- https://docs.artosai.com/api-reference/authentication.md\n- https://docs.artosai.com/single-tenant/okta-jwt.md\n- https://docs.artosai.com/sdk-reference/npm-auth-setup.md\n- https://docs.artosai.com/api-reference/authentication\ndescription: Authentication schemes for Artos API\nschemes:\n- type: http-bearer\n  name: Okta access-token JWT\n  evidence: 'Artos API requests use an Okta-issued access-token JWT. Include the token as a Bearer token:'\n  location: header\n  header: Authorization\n  how_to_obtain: Sign in through your organization's Okta application and request an access token for the Artos API.\ndocs: https://docs.artosai.com/api-reference/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/artos/authentication/artos-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Life Sciences
- Regulatory Writing
- Medical Writing
- Document Generation
- Artificial Intelligence
- Templates
---
