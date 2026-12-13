---
anonymous_access: false
api_key_in: []
api_specs:
- filename: zoho-writer-combine-api-openapi.yml
  format: yaml
  label: Zoho Writer Combine API
  slug: zoho-writer-combine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-writer/openapi/zoho-writer-combine-api-openapi.yml
- filename: zoho-writer-documents-api-openapi.yml
  format: yaml
  label: Zoho Writer Documents API
  slug: zoho-writer-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-writer/openapi/zoho-writer-documents-api-openapi.yml
- filename: zoho-writer-merge-api-openapi.yml
  format: yaml
  label: Zoho Writer Merge API
  slug: zoho-writer-merge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-writer/openapi/zoho-writer-merge-api-openapi.yml
- filename: zoho-writer-signatures-api-openapi.yml
  format: yaml
  label: Zoho Writer Signatures API
  slug: zoho-writer-signatures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-writer/openapi/zoho-writer-signatures-api-openapi.yml
- filename: zoho-writer-templates-api-openapi.yml
  format: yaml
  label: Zoho Writer Templates API
  slug: zoho-writer-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-writer/openapi/zoho-writer-templates-api-openapi.yml
- filename: zoho-writer-translation-api-openapi.yml
  format: yaml
  label: Zoho Writer Translation API
  slug: zoho-writer-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-writer/openapi/zoho-writer-translation-api-openapi.yml
- filename: zoho-writer-publish-api-openapi.yml
  format: yaml
  label: Zoho Writer Publish API
  slug: zoho-writer-publish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-writer/openapi/zoho-writer-publish-api-openapi.yml
- filename: zoho-writer-sign-api-openapi.yml
  format: yaml
  label: Zoho Writer Sign API
  slug: zoho-writer-sign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-writer/openapi/zoho-writer-sign-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Zoho Writer Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Zoho Writer secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Zoho Writer
provider_slug: zoho-writer
scheme_count: 1
schemes:
- description: OAuth 2.0 authentication. Refer to https://www.zoho.com/writer/help/api/v1/oauth-2.html for setup.
  flows:
  - authorizationUrl: https://accounts.zoho.com/oauth/v2/auth
    flow: authorizationCode
    scopes: 6
    tokenUrl: https://accounts.zoho.com/oauth/v2/token
  name: OAuth2
  sources:
  - openapi/zoho-writer-combine-api-openapi.yml
  - openapi/zoho-writer-documents-api-openapi.yml
  - openapi/zoho-writer-merge-api-openapi.yml
  - openapi/zoho-writer-signatures-api-openapi.yml
  type: oauth2
slug: zoho-writer-authentication
source_filename: zoho-writer-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/zoho-writer-combine-api-openapi.yml, openapi/zoho-writer-documents-api-openapi.yml,\n  openapi/zoho-writer-merge-api-openapi.yml, openapi/zoho-writer-signatures-api-openapi.yml\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: OAuth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.zoho.com/oauth/v2/auth\n    tokenUrl: https://accounts.zoho.com/oauth/v2/token\n    scopes: 6\n  description: OAuth 2.0 authentication. Refer to https://www.zoho.com/writer/help/api/v1/oauth-2.html\n    for setup.\n  sources:\n  - openapi/zoho-writer-combine-api-openapi.yml\n  - openapi/zoho-writer-documents-api-openapi.yml\n  - openapi/zoho-writer-merge-api-openapi.yml\n  - openapi/zoho-writer-signatures-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/zoho-writer/authentication/zoho-writer-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Documents
- Word Processor
- Mail Merge
- Document Generation
- E-Signature
- Zoho
- Office Suite
- Automation
---
