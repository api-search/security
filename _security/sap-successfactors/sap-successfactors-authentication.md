---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sap-successfactors-empemployment-api-openapi.yml
  format: yaml
  label: SAP SuccessFactors EmpEmployment API
  slug: sap-successfactors-empemployment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-successfactors/openapi/sap-successfactors-empemployment-api-openapi.yml
- filename: sap-successfactors-empjob-api-openapi.yml
  format: yaml
  label: SAP SuccessFactors EmpJob API
  slug: sap-successfactors-empjob-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-successfactors/openapi/sap-successfactors-empjob-api-openapi.yml
- filename: sap-successfactors-focompany-api-openapi.yml
  format: yaml
  label: SAP SuccessFactors FOCompany API
  slug: sap-successfactors-focompany-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-successfactors/openapi/sap-successfactors-focompany-api-openapi.yml
- filename: sap-successfactors-perperson-api-openapi.yml
  format: yaml
  label: SAP SuccessFactors PerPerson API
  slug: sap-successfactors-perperson-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-successfactors/openapi/sap-successfactors-perperson-api-openapi.yml
- filename: sap-successfactors-upsert-api-openapi.yml
  format: yaml
  label: SAP SuccessFactors Upsert API
  slug: sap-successfactors-upsert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-successfactors/openapi/sap-successfactors-upsert-api-openapi.yml
- filename: sap-successfactors-user-api-openapi.yml
  format: yaml
  label: SAP SuccessFactors User API
  slug: sap-successfactors-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-successfactors/openapi/sap-successfactors-user-api-openapi.yml
- filename: sap-successfactors-user-userid-api-openapi.yml
  format: yaml
  label: SAP SuccessFactors User('{userId}') API
  slug: sap-successfactors-user-userid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-successfactors/openapi/sap-successfactors-user-userid-api-openapi.yml
- filename: sap-successfactors-oauth-api-openapi.yml
  format: yaml
  label: SAP SuccessFactors OAUTH API
  slug: sap-successfactors-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-successfactors/openapi/sap-successfactors-oauth-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SAP SuccessFactors Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: SAP SuccessFactors secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: SAP SuccessFactors
provider_slug: sap-successfactors
scheme_count: 2
schemes:
- description: OAuth 2.0 SAML bearer assertion flow.
  flows:
  - flow: clientCredentials
    scopes: 0
    tokenUrl: https://api.successfactors.com/oauth/token
  name: oauth2
  sources:
  - openapi/sap-successfactors-empemployment-api-openapi.yml
  - openapi/sap-successfactors-empjob-api-openapi.yml
  - openapi/sap-successfactors-focompany-api-openapi.yml
  - openapi/sap-successfactors-oauth-api-openapi.yml
  - openapi/sap-successfactors-perperson-api-openapi.yml
  - openapi/sap-successfactors-upsert-api-openapi.yml
  - openapi/sap-successfactors-user-api-openapi.yml
  - openapi/sap-successfactors-user-userid-api-openapi.yml
  type: oauth2
- description: HTTP Basic auth with username@companyId and password.
  name: basicAuth
  scheme: basic
  sources:
  - openapi/sap-successfactors-empemployment-api-openapi.yml
  - openapi/sap-successfactors-empjob-api-openapi.yml
  - openapi/sap-successfactors-focompany-api-openapi.yml
  - openapi/sap-successfactors-oauth-api-openapi.yml
  - openapi/sap-successfactors-perperson-api-openapi.yml
  - openapi/sap-successfactors-upsert-api-openapi.yml
  - openapi/sap-successfactors-user-api-openapi.yml
  - openapi/sap-successfactors-user-userid-api-openapi.yml
  type: http
slug: sap-successfactors-authentication
source_filename: sap-successfactors-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: searched\nsource: https://help.sap.com/docs/successfactors-platform/sap-successfactors-api-reference-guide-odata-v2/authentication?locale=en-US&state=PRODUCTION&version=2611\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.successfactors.com/oauth/token\n    scopes: 0\n  description: OAuth 2.0 SAML bearer assertion flow.\n  sources:\n  - openapi/sap-successfactors-empemployment-api-openapi.yml\n  - openapi/sap-successfactors-empjob-api-openapi.yml\n  - openapi/sap-successfactors-focompany-api-openapi.yml\n  - openapi/sap-successfactors-oauth-api-openapi.yml\n  - openapi/sap-successfactors-perperson-api-openapi.yml\n  - openapi/sap-successfactors-upsert-api-openapi.yml\n  - openapi/sap-successfactors-user-api-openapi.yml\n  - openapi/sap-successfactors-user-userid-api-openapi.yml\n- name: basicAuth\n  type:\
  \ http\n  scheme: basic\n  description: HTTP Basic auth with username@companyId and password.\n  sources:\n  - openapi/sap-successfactors-empemployment-api-openapi.yml\n  - openapi/sap-successfactors-empjob-api-openapi.yml\n  - openapi/sap-successfactors-focompany-api-openapi.yml\n  - openapi/sap-successfactors-oauth-api-openapi.yml\n  - openapi/sap-successfactors-perperson-api-openapi.yml\n  - openapi/sap-successfactors-upsert-api-openapi.yml\n  - openapi/sap-successfactors-user-api-openapi.yml\n  - openapi/sap-successfactors-user-userid-api-openapi.yml\ndocs: https://help.sap.com/docs/successfactors-platform/sap-successfactors-api-reference-guide-odata-v2/authentication?locale=en-US&state=PRODUCTION&version=2611\ndocumented_methods:\n- name: OpenID Connect (OIDC)\n  note: for instances integrated with SAP Identity Authentication Services (IAS)\n- name: OAuth 2.0\n  note: SAML bearer assertion from a trusted identity provider\n- name: HTTP Basic Authentication\n  status: deprecated\n\
  \  note: Accessing APIs using HTTP Basic Authentication has been deprecated and will soon be retired.\n"
source_yaml_url: https://artifacts.apis.io/sap-successfactors/authentication/sap-successfactors-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- HCM
- Human Resources
- Talent Management
- Payroll
- Enterprise
- SAP
---
