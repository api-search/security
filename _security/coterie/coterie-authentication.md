---
anonymous_access: false
api_key_in: []
api_specs:
- filename: coterie-applications-api-openapi.yml
  format: yaml
  label: Coterie Insurance Applications API
  slug: coterie-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coterie/openapi/coterie-applications-api-openapi.yml
- filename: coterie-documents-api-openapi.yml
  format: yaml
  label: Coterie Insurance Documents API
  slug: coterie-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coterie/openapi/coterie-documents-api-openapi.yml
- filename: coterie-industry-api-openapi.yml
  format: yaml
  label: Coterie Insurance Industry API
  slug: coterie-industry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coterie/openapi/coterie-industry-api-openapi.yml
- filename: coterie-policies-api-openapi.yml
  format: yaml
  label: Coterie Insurance Policies API
  slug: coterie-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coterie/openapi/coterie-policies-api-openapi.yml
- filename: coterie-quotes-api-openapi.yml
  format: yaml
  label: Coterie Insurance Quotes API
  slug: coterie-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coterie/openapi/coterie-quotes-api-openapi.yml
- filename: coterie-webhooks-api-openapi.yml
  format: yaml
  label: Coterie Insurance Webhooks API
  slug: coterie-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coterie/openapi/coterie-webhooks-api-openapi.yml
- filename: coterie-authentication-api-openapi.yml
  format: yaml
  label: Coterie Insurance Authentication API
  slug: coterie-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coterie/openapi/coterie-authentication-api-openapi.yml
- filename: coterie-health-monitoring-api-openapi.yml
  format: yaml
  label: Coterie Insurance Health Monitoring API
  slug: coterie-health-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coterie/openapi/coterie-health-monitoring-api-openapi.yml
- filename: coterie-policy-api-openapi.yml
  format: yaml
  label: Coterie Insurance Policy API
  slug: coterie-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coterie/openapi/coterie-policy-api-openapi.yml
- filename: coterie-quote-api-openapi.yml
  format: yaml
  label: Coterie Insurance Quote API
  slug: coterie-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coterie/openapi/coterie-quote-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Coterie Insurance Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: Coterie Insurance secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: Coterie Insurance
provider_slug: coterie
scheme_count: 2
schemes:
- description: Pass your Coterie API key as a Bearer token in the Authorization header. Channel partners are issued a Publishable Key (client-side) and a Secret Key (server-side only); some operations require the Secret Key. Partners may also authenticate via OAuth2 client-credentials to obtain a Bearer access token. Producer attribution uses the token producer_{producerId} form.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/coterie-openapi.yml
  type: http
- flows:
  - flow: clientCredentials
    scopes: 0
    tokenUrl: https://api.coterieinsurance.com/v1/oauth/token
  name: oauth2
  sources:
  - openapi/coterie-openapi.yml
  type: oauth2
slug: coterie-authentication
source_filename: coterie-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/coterie-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Pass your Coterie API key as a Bearer token in the Authorization header. Channel\n    partners are issued a Publishable Key (client-side) and a Secret Key (server-side only);\n    some operations require the Secret Key. Partners may also authenticate via OAuth2 client-credentials\n    to obtain a Bearer access token. Producer attribution uses the token producer_{producerId}\n    form.\n  sources:\n  - openapi/coterie-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.coterieinsurance.com/v1/oauth/token\n    scopes: 0\n  sources:\n  - openapi/coterie-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/coterie/authentication/coterie-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Fintech
- Insurance
- Commercial Insurance
- Small Business
- Embedded Insurance
- Insurtech
---
