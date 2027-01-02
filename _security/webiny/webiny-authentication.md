---
anonymous_access: false
api_key_in: []
api_specs:
- filename: webiny-openapi-generated.yml
  format: yaml
  label: Webiny API
  slug: webiny-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webiny/openapi/_ae-authored/webiny-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Webiny Authentication
name_suffix: Authentication
oauth_flows: []
overview: Webiny declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Webiny
provider_slug: webiny
scheme_count: 3
schemes:
- description: All three Headless CMS GraphQL APIs (Read, Preview, Manage) require an API key. Keys are created in Settings → Access Management → API Keys in the Webiny Admin, with permissions configured per key (Read, Preview, Manage).
  format: 'Authorization: Bearer {your-api-key}'
  header: Authorization
  in: header
  name: API key
  scheme: bearer
  type: http
- description: In multi-tenant deployments API keys are tenant-specific and the tenant ID is passed via the `x-tenant` header (SDK option `tenant`, defaults to "root").
  in: header
  name: x-tenant
  type: header
- description: Admin users authenticate via Amazon Cognito; Cognito federation (external IdPs) is documented. Not used for API-key calls.
  docs: https://www.webiny.com/docs/security/cognito-federation
  name: Admin user sign-in
  type: sso
slug: webiny-authentication
source_filename: webiny-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.webiny.com/docs/headless-cms/graphql-api-overview\ndocs: https://www.webiny.com/docs/headless-cms/graphql-api-overview\nname: Webiny authentication\nschemes:\n- type: http\n  scheme: bearer\n  name: API key\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer {your-api-key}'\n  description: All three Headless CMS GraphQL APIs (Read, Preview, Manage) require an API key. Keys are created in Settings → Access Management → API Keys in the Webiny Admin, with permissions configured per key (Read, Preview, Manage).\n- type: header\n  name: x-tenant\n  in: header\n  description: In multi-tenant deployments API keys are tenant-specific and the tenant ID is passed via the `x-tenant` header (SDK option `tenant`, defaults to \"root\").\n- type: sso\n  name: Admin user sign-in\n  description: Admin users authenticate via Amazon Cognito; Cognito federation (external IdPs) is documented. Not used for API-key\
  \ calls.\n  docs: https://www.webiny.com/docs/security/cognito-federation\npermissions_docs: https://www.webiny.com/docs/security/roles\nnote: Webiny is self-hosted in the customer's AWS account; there is no shared public API host — endpoints are per deployment (https://{your-api-url}/cms/read|preview|manage), listed by `yarn webiny info`. No OAuth2 flow for the content APIs is documented.\n"
source_yaml_url: https://artifacts.apis.io/webiny/authentication/webiny-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Headless CMS
- Content Management
- Open Source
- Serverless
- GraphQL
- Multi-Tenancy
- Amazon Web Services
---
