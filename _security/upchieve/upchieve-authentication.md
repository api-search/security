---
anonymous_access: false
api_key_in: []
api_specs:
- filename: upchieve-authorization-api-openapi.yml
  format: yaml
  label: UPchieve Authorization API
  slug: upchieve-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upchieve/openapi/upchieve-authorization-api-openapi.yml
- filename: upchieve-calendar-api-openapi.yml
  format: yaml
  label: UPchieve Calendar API
  slug: upchieve-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upchieve/openapi/upchieve-calendar-api-openapi.yml
- filename: upchieve-contact-api-openapi.yml
  format: yaml
  label: UPchieve Contact API
  slug: upchieve-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upchieve/openapi/upchieve-contact-api-openapi.yml
- filename: upchieve-education-api-openapi.yml
  format: yaml
  label: UPchieve Education API
  slug: upchieve-education-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upchieve/openapi/upchieve-education-api-openapi.yml
- filename: upchieve-eligibility-api-openapi.yml
  format: yaml
  label: UPchieve Eligibility API
  slug: upchieve-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upchieve/openapi/upchieve-eligibility-api-openapi.yml
- filename: upchieve-feedback-api-openapi.yml
  format: yaml
  label: UPchieve Feedback API
  slug: upchieve-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upchieve/openapi/upchieve-feedback-api-openapi.yml
- filename: upchieve-moderate-message-api-openapi.yml
  format: yaml
  label: UPchieve moderate message API
  slug: upchieve-moderate-message-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upchieve/openapi/upchieve-moderate-message-api-openapi.yml
- filename: upchieve-notification-api-openapi.yml
  format: yaml
  label: UPchieve Notification API
  slug: upchieve-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upchieve/openapi/upchieve-notification-api-openapi.yml
- filename: upchieve-progress-reports-api-openapi.yml
  format: yaml
  label: UPchieve Progress Reports API
  slug: upchieve-progress-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upchieve/openapi/upchieve-progress-reports-api-openapi.yml
- filename: upchieve-reference-api-openapi.yml
  format: yaml
  label: UPchieve Reference API
  slug: upchieve-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upchieve/openapi/upchieve-reference-api-openapi.yml
- filename: upchieve-referral-api-openapi.yml
  format: yaml
  label: UPchieve Referral API
  slug: upchieve-referral-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upchieve/openapi/upchieve-referral-api-openapi.yml
- filename: upchieve-reports-api-openapi.yml
  format: yaml
  label: UPchieve Reports API
  slug: upchieve-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upchieve/openapi/upchieve-reports-api-openapi.yml
- filename: upchieve-session-api-openapi.yml
  format: yaml
  label: UPchieve Session API
  slug: upchieve-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upchieve/openapi/upchieve-session-api-openapi.yml
- filename: upchieve-students-api-openapi.yml
  format: yaml
  label: UPchieve Students API
  slug: upchieve-students-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upchieve/openapi/upchieve-students-api-openapi.yml
- filename: upchieve-subjects-api-openapi.yml
  format: yaml
  label: UPchieve Subjects API
  slug: upchieve-subjects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upchieve/openapi/upchieve-subjects-api-openapi.yml
- filename: upchieve-survey-api-openapi.yml
  format: yaml
  label: UPchieve Survey API
  slug: upchieve-survey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upchieve/openapi/upchieve-survey-api-openapi.yml
- filename: upchieve-training-api-openapi.yml
  format: yaml
  label: UPchieve Training API
  slug: upchieve-training-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upchieve/openapi/upchieve-training-api-openapi.yml
- filename: upchieve-twilio-api-openapi.yml
  format: yaml
  label: UPchieve Twilio API
  slug: upchieve-twilio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upchieve/openapi/upchieve-twilio-api-openapi.yml
- filename: upchieve-user-api-openapi.yml
  format: yaml
  label: UPchieve User API
  slug: upchieve-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upchieve/openapi/upchieve-user-api-openapi.yml
- filename: upchieve-utility-api-openapi.yml
  format: yaml
  label: UPchieve Utility API
  slug: upchieve-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upchieve/openapi/upchieve-utility-api-openapi.yml
- filename: upchieve-verification-api-openapi.yml
  format: yaml
  label: UPchieve Verification API
  slug: upchieve-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upchieve/openapi/upchieve-verification-api-openapi.yml
- filename: upchieve-volunteers-api-openapi.yml
  format: yaml
  label: UPchieve Volunteers API
  slug: upchieve-volunteers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upchieve/openapi/upchieve-volunteers-api-openapi.yml
auth_types: []
description: The UPchieve backend API authenticates browser sessions with a session cookie plus a CSRF token header, as declared in the OpenAPI published in the open-source UPchieve/server repository. There is no API key, OAuth or third-party developer credential.
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: UPchieve Authentication
name_suffix: Authentication
oauth_flows: []
overview: UPchieve declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: UPchieve
provider_slug: upchieve
scheme_count: 2
schemes:
- in: cookie
  name: cookieAuth
  note: Express session cookie set after POST /auth/login (not called by this pass).
  parameter: connect.sid
  type: apiKey
- in: header
  name: csrfTokenAuth
  note: CSRF token obtained from GET /api/csrftoken (not called by this pass).
  parameter: X-CSRF-TOKEN
  type: apiKey
slug: upchieve-authentication
source_filename: upchieve-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: UPchieve authentication\ngenerated: '2026-12-24'\nmethod: derived\nsource: openapi/upchieve-openapi.yml (components.securitySchemes; from https://raw.githubusercontent.com/UPchieve/server/main/server/swagger/swagger.yaml)\ndescription: The UPchieve backend API authenticates browser sessions with a session cookie plus a CSRF token header, as declared in the OpenAPI published in the open-source UPchieve/server repository. There is no API key, OAuth or third-party developer credential.\nschemes:\n- name: cookieAuth\n  type: apiKey\n  in: cookie\n  parameter: connect.sid\n  note: Express session cookie set after POST /auth/login (not called by this pass).\n- name: csrfTokenAuth\n  type: apiKey\n  in: header\n  parameter: X-CSRF-TOKEN\n  note: CSRF token obtained from GET /api/csrftoken (not called by this pass).\nrelated_docs:\n- url: https://help.upchieve.org/en/articles/77-getting-started-as-a-coach.md\n  note: 'Describes app sign-in for rostered students, not API auth:\
  \ \"which will generate passwords you may share with your students for Basic Authentication (username and password) sign-in.\" An earlier extraction misread this as an HTTP Basic API scheme; corrected 2026-12-24.'\n"
source_yaml_url: https://artifacts.apis.io/upchieve/authentication/upchieve-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Education
- Tutoring
- Non-Profit
- EdTech
- Open Source
- Volunteering
---
