---
anonymous_access: false
api_key_in: []
api_specs:
- filename: bouygues-telecom-checkeligibilityforportability-api-openapi.yml
  format: yaml
  label: Bouygues Telecom Check Eligibility For Portability API
  slug: bouygues-telecom-checkeligibilityforportability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bouygues-telecom/openapi/bouygues-telecom-checkeligibilityforportability-api-openapi.yml
- filename: bouygues-telecom-checkemailaddress-api-openapi.yml
  format: yaml
  label: Bouygues Telecom Check Email Address API
  slug: bouygues-telecom-checkemailaddress-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bouygues-telecom/openapi/bouygues-telecom-checkemailaddress-api-openapi.yml
- filename: bouygues-telecom-checkiban-api-openapi.yml
  format: yaml
  label: Bouygues Telecom Check Iban API
  slug: bouygues-telecom-checkiban-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bouygues-telecom/openapi/bouygues-telecom-checkiban-api-openapi.yml
- filename: bouygues-telecom-createcustomeraccount-api-openapi.yml
  format: yaml
  label: Bouygues Telecom Create Customer Account API
  slug: bouygues-telecom-createcustomeraccount-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bouygues-telecom/openapi/bouygues-telecom-createcustomeraccount-api-openapi.yml
- filename: bouygues-telecom-customer-management-api-openapi.yml
  format: yaml
  label: Bouygues Telecom Customer Management API
  slug: bouygues-telecom-customer-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bouygues-telecom/openapi/bouygues-telecom-customer-management-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Bouygues Telecom Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: Bouygues Telecom secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: Bouygues Telecom
provider_slug: bouygues-telecom
scheme_count: 2
schemes:
- flows:
  - flow: clientCredentials
    scopes: 0
    tokenUrl: https://oauth2.bouyguestelecom.fr/token
  name: checkEmailAddress_auth
  sources:
  - openapi/bouygues-telecom-check-email-address-openapi.yml
  - openapi/bouygues-telecom-check-iban-openapi.yml
  - openapi/bouygues-telecom-check-portability-openapi.yml
  - openapi/bouygues-telecom-create-customer-account-openapi.yml
  type: oauth2
- bearerFormat: jwt
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/bouygues-telecom-check-mobile-data-usage-openapi.yml
  type: http
slug: bouygues-telecom-authentication
source_filename: bouygues-telecom-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: searched\nsource: openapi/bouygues-telecom-check-email-address-openapi.yml, openapi/bouygues-telecom-check-iban-openapi.yml,\n  openapi/bouygues-telecom-check-mobile-data-usage-openapi.yml, openapi/bouygues-telecom-check-portability-openapi.yml,\n  openapi/bouygues-telecom-create-customer-account-openapi.yml; https://developer.bouyguestelecom.fr/news/how-discover-oauth-endpoints\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: checkEmailAddress_auth\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://oauth2.bouyguestelecom.fr/token\n    scopes: 0\n  sources:\n  - openapi/bouygues-telecom-check-email-address-openapi.yml\n  - openapi/bouygues-telecom-check-iban-openapi.yml\n  - openapi/bouygues-telecom-check-portability-openapi.yml\n  - openapi/bouygues-telecom-create-customer-account-openapi.yml\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: jwt\n\
  \  sources:\n  - openapi/bouygues-telecom-check-mobile-data-usage-openapi.yml\ndocs: https://developer.bouyguestelecom.fr/news/how-discover-oauth-endpoints\nopenid_configuration:\n  production: https://oauth2.bouyguestelecom.fr/.well-known/openid-configuration\n  staging: https://oauth2.sandbox.bouyguestelecom.fr/ap4/.well-known/openid-configuration\nflows_documented:\n- APP CREDENTIALS FLOW (client credentials, client_id/client_secret issued per App\n  after Bouygues Telecom approval)\n- USER LOGIN FLOW (authorization code via the Bouygues Telecom authentication screen,\n  used by CreateShoppingCart)\nonboarding: Create a developer account, create an application selecting API products,\n  wait for an email from Bouygues Telecom approving the App, then retrieve credentials\n  from the App details in the portal.\ndocs_additional:\n- https://developer.bouyguestelecom.fr/docs/getting-started\n- https://developer.bouyguestelecom.fr/news/functional-course-secured-mocks\n"
source_yaml_url: https://artifacts.apis.io/bouygues-telecom/authentication/bouygues-telecom-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Telecommunications
- Mobile
- Internet Service Provider
- France
- Customer Management
---
