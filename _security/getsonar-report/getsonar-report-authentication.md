---
anonymous_access: false
api_key_in: []
api_specs:
- filename: getsonar-report-agents-api-openapi.yml
  format: yaml
  label: SONAR KYB Agents API
  slug: getsonar-report-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getsonar-report/openapi/getsonar-report-agents-api-openapi.yml
- filename: getsonar-report-auth-api-openapi.yml
  format: yaml
  label: SONAR KYB Auth API
  slug: getsonar-report-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getsonar-report/openapi/getsonar-report-auth-api-openapi.yml
- filename: getsonar-report-companies-api-openapi.yml
  format: yaml
  label: SONAR KYB Companies API
  slug: getsonar-report-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getsonar-report/openapi/getsonar-report-companies-api-openapi.yml
- filename: getsonar-report-meta-api-openapi.yml
  format: yaml
  label: SONAR KYB Meta API
  slug: getsonar-report-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getsonar-report/openapi/getsonar-report-meta-api-openapi.yml
- filename: getsonar-report-usage-api-openapi.yml
  format: yaml
  label: SONAR KYB Usage API
  slug: getsonar-report-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getsonar-report/openapi/getsonar-report-usage-api-openapi.yml
auth_types: []
description: Authentication for the Companies House API used by SONAR KYB
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SONAR KYB Authentication
name_suffix: Authentication
oauth_flows: []
overview: SONAR KYB declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SONAR KYB
provider_slug: getsonar-report
scheme_count: 1
schemes:
- evidence: make a first call with HTTP basic authentication, the key as the username and an empty password
  header: Authorization
  how_to_obtain: Register a user account on the Companies House Developer Hub, create an application and generate an API key; the key is used as the username in HTTP basic auth with an empty password.
  location: header
  name: HTTP Basic Authentication
  type: http-basic
slug: getsonar-report-authentication
source_filename: getsonar-report-authentication.yml
source_heading: Authentication Profile
source_url: https://getsonar.report/guides/companies-house-api
source_yaml: "generated: '2026-12-12'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://getsonar.report/guides/companies-house-api\nsources:\n- https://getsonar.report/guides/companies-house-api\n- https://getsonar.report/guides/kyb-checklist-vendor-onboarding\ndescription: Authentication for the Companies House API used by SONAR KYB\nschemes:\n- type: http-basic\n  name: HTTP Basic Authentication\n  evidence: make a first call with HTTP basic authentication, the key as the username and an empty password\n  location: header\n  header: Authorization\n  how_to_obtain: Register a user account on the Companies House Developer Hub, create an application and generate an API key; the key is used\n    as the username in HTTP basic auth with an empty password.\nnote: No OAuth2, API key in query, bearer token, JWT, HMAC, or mTLS schemes are described on the page.\ndocs: https://getsonar.report/guides/companies-house-api\n"
source_yaml_url: https://artifacts.apis.io/getsonar-report/authentication/getsonar-report-authentication.yml
summary_line: 1 scheme
tags:
- Company
- KYB
- Compliance
- Due Diligence
---
