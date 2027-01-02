---
anonymous_access: false
api_key_in:
- query
api_specs:
- filename: google-cloud-error-reporting-projects-api-openapi.yml
  format: yaml
  label: Google Cloud Error Reporting Cloud Error Reporting Projects API
  slug: google-cloud-error-reporting-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-error-reporting/openapi/google-cloud-error-reporting-projects-api-openapi.yml
- filename: google-cloud-error-reporting-v1beta1-api-openapi.yml
  format: yaml
  label: Google Cloud Error Reporting V1beta1 API
  slug: google-cloud-error-reporting-v1beta1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-error-reporting/openapi/google-cloud-error-reporting-v1beta1-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Google Cloud Error Reporting Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Google Cloud Error Reporting secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Google Cloud Error Reporting
provider_slug: google-cloud-error-reporting
scheme_count: 2
schemes:
- description: API key; accepted by methods that do not need user data.
  in: query
  name: apiKey
  parameter: key
  sources:
  - openapi/google-cloud-error-reporting-projects-api-openapi.yml
  type: apiKey
- flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/auth
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://oauth2.googleapis.com/token
  name: oauth2
  sources:
  - openapi/google-cloud-error-reporting-projects-api-openapi.yml
  type: oauth2
slug: google-cloud-error-reporting-authentication
source_filename: google-cloud-error-reporting-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.cloud.google.com/error-reporting/docs/reference/authentication\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - query\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: apiKey\n  type: apiKey\n  in: query\n  parameter: key\n  description: API key; accepted by methods that do not need user data.\n  sources:\n  - openapi/google-cloud-error-reporting-projects-api-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/auth\n    tokenUrl: https://oauth2.googleapis.com/token\n    scopes: 1\n  sources:\n  - openapi/google-cloud-error-reporting-projects-api-openapi.yml\nderived_from: openapi/google-cloud-error-reporting-projects-api-openapi.yml\ndocs: https://docs.cloud.google.com/error-reporting/docs/reference/authentication\ndocumented_methods:\n- method: Application Default Credentials (ADC)\n  note: Client\
  \ libraries look for credentials in a set of defined locations (ADC) and use them to authenticate requests.\n- method: gcloud CLI credentials\n  note: REST calls to the Error Reporting API can be authenticated with gcloud CLI credentials or ADC.\n- method: User credentials (local development)\n  note: Provided to ADC via the gcloud CLI.\n- method: Service account impersonation\n  note: Requires the Service Account Token Creator (roles/iam.serviceAccountTokenCreator) IAM role.\nnote: The Error Reporting authentication page documents ADC, gcloud credentials and service-account impersonation (all yielding OAuth 2.0 bearer tokens); it does not discuss API keys. The apiKey scheme\n  comes from the Discovery-generated contract.\ndocs_related:\n- https://docs.cloud.google.com/docs/authentication\n- https://docs.cloud.google.com/docs/authentication/rest\n"
source_yaml_url: https://artifacts.apis.io/google-cloud-error-reporting/authentication/google-cloud-error-reporting-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Debugging
- Developer Tools
- Error Reporting
- Errors
- Exceptions
- Google Cloud
- Observability
- Reliability
---
