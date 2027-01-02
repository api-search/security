---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tsgglobal-administration-api-openapi.yml
  format: yaml
  label: TSG Global Administration API
  slug: tsgglobal-administration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-administration-api-openapi.yml
- filename: tsgglobal-brands-api-openapi.yml
  format: yaml
  label: TSG Global Brands API
  slug: tsgglobal-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-brands-api-openapi.yml
- filename: tsgglobal-business-applications-api-openapi.yml
  format: yaml
  label: TSG Global Business applications API
  slug: tsgglobal-business-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-business-applications-api-openapi.yml
- filename: tsgglobal-business-questions-api-openapi.yml
  format: yaml
  label: TSG Global Business questions API
  slug: tsgglobal-business-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-business-questions-api-openapi.yml
- filename: tsgglobal-campaigns-api-openapi.yml
  format: yaml
  label: TSG Global Campaigns API
  slug: tsgglobal-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-campaigns-api-openapi.yml
- filename: tsgglobal-getting-started-api-openapi.yml
  format: yaml
  label: TSG Global Getting started API
  slug: tsgglobal-getting-started-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-getting-started-api-openapi.yml
- filename: tsgglobal-guided-intake-api-openapi.yml
  format: yaml
  label: TSG Global Guided intake API
  slug: tsgglobal-guided-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-guided-intake-api-openapi.yml
- filename: tsgglobal-mms-api-openapi.yml
  format: yaml
  label: TSG Global MMS API
  slug: tsgglobal-mms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-mms-api-openapi.yml
- filename: tsgglobal-mms-templates-api-openapi.yml
  format: yaml
  label: TSG Global MMS templates API
  slug: tsgglobal-mms-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-mms-templates-api-openapi.yml
- filename: tsgglobal-number-configuration-api-openapi.yml
  format: yaml
  label: TSG Global Number configuration API
  slug: tsgglobal-number-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-number-configuration-api-openapi.yml
- filename: tsgglobal-number-pools-api-openapi.yml
  format: yaml
  label: TSG Global Number pools API
  slug: tsgglobal-number-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-number-pools-api-openapi.yml
- filename: tsgglobal-partner-assessment-api-openapi.yml
  format: yaml
  label: TSG Global Partner assessment API
  slug: tsgglobal-partner-assessment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-partner-assessment-api-openapi.yml
- filename: tsgglobal-registrations-api-openapi.yml
  format: yaml
  label: TSG Global Registrations API
  slug: tsgglobal-registrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-registrations-api-openapi.yml
- filename: tsgglobal-sms-api-openapi.yml
  format: yaml
  label: TSG Global SMS API
  slug: tsgglobal-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-sms-api-openapi.yml
auth_types: []
description: Authentication methods for TSG Global APIs
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TSG Global Authentication
name_suffix: Authentication
oauth_flows: []
overview: TSG Global declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: TSG Global
provider_slug: tsgglobal
scheme_count: 1
schemes:
- evidence: When you query the API, you will want to pass your credentials in the header, with the header name "Authorization" and the value as "Bearer <token>".
  header: Authorization
  how_to_obtain: Generate a Bearer token via POST https://api.portal.tsgglobal.world/account/login using your Customer Portal email and password. The token lasts for 7 days.
  location: header
  name: Bearer Token
  type: http-bearer
slug: tsgglobal-authentication
source_filename: tsgglobal-authentication.yml
source_heading: Authentication Profile
source_url: https://support.tsgglobal.com/docs/graphql-api-and-authentication
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://support.tsgglobal.com/docs/graphql-api-and-authentication\nsources:\n- https://support.tsgglobal.com/docs/graphql-api-and-authentication\n- https://support.tsgglobal.com/docs/tnid/authentication/company-authentication\n- https://support.tsgglobal.com/docs/tnid/authentication/user-authentication\n- https://support.tsgglobal.com/docs/tnid/authentication/refresh-token\ndescription: Authentication methods for TSG Global APIs\nschemes:\n- type: http-bearer\n  name: Bearer Token\n  evidence: When you query the API, you will want to pass your credentials in the header, with the header name \"Authorization\" and the value as\n    \"Bearer <token>\".\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a Bearer token via POST https://api.portal.tsgglobal.world/account/login using your Customer Portal email and password.\n    The token lasts for 7 days.\ndocs: https://support.tsgglobal.com/docs/graphql-api-and-authentication\n"
source_yaml_url: https://artifacts.apis.io/tsgglobal/authentication/tsgglobal-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Telecommunications
- SMS
- MMS
- Voice
- Phone Numbers
- 10DLC
- Messaging Compliance
- CPaaS
---
