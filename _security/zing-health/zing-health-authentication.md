---
anonymous_access: false
api_key_in: []
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Zing Health Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zing Health secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Zing Health
provider_slug: zing-health
scheme_count: 1
schemes:
- demo_authorization_url: https://auth.1uphealthdemo.com/oauth2/authorize/test
  demo_token_url: https://auth.1uphealthdemo.com/oauth2/token
  description: 'Third-party apps register a client in the 1up Dev Portal (client_id and client_secret), the member signs in to the health plan''s auth app and approves data sharing, and the app exchanges the returned code ("valid for 5 minutes") at the token endpoint with grant_type=authorization_code. The access_token is sent as "Authorization: Bearer {access_token}" on FHIR R4 requests.'
  flow: authorizationCode
  member_verification: Member first name, last name, birth date and member ID, then an emailed authorization code (1upHealth hosted auth app), or the health plan's own IdP / member portal.
  name: smartOnFhirAuthorizationCode
  production_access: Email cms-prod-access@1up.health with a Privacy & Security Attestation Questionnaire, a screen recording against the Demo Health Plan, app terms, privacy policy and contacts; keys are then synced to CMS Health Plan customer environments.
  token_refresh: Refreshable (Flexpa directory, "Token type"); max auth period "Indefinitely"
  type: oauth2
slug: zing-health-authentication
source_filename: zing-health-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: searched\nsource:\n- https://www.flexpa.com/docs/network/directory/dfdee388-52d5-4638-85d8-358e4db1feda\n- https://docs.1up.health/docs/patient-access/dev-implementation\n- https://docs.1up.health/docs/get-started/o-auth\ndocs: https://docs.1up.health/docs/patient-access/dev-implementation\nnote: Zing Health publishes no developer documentation of its own. The Flexpa endpoint directory lists a \"Zing Health\n  Patient Access API\" whose Documentation link is 1upHealth's CMS Patient Access docs, so the scheme below is the one\n  1upHealth documents for every health plan it hosts; it is not a Zing-authored statement. No Zing-specific base URL\n  or authorization endpoint is published.\nsummary:\n  types:\n  - oauth2\nschemes:\n- name: smartOnFhirAuthorizationCode\n  type: oauth2\n  flow: authorizationCode\n  description: 'Third-party apps register a client in the 1up Dev Portal (client_id and client_secret), the member signs\n    in to the health\
  \ plan''s auth app and approves data sharing, and the app exchanges the returned code (\"valid for 5\n    minutes\") at the token endpoint with grant_type=authorization_code. The access_token is sent as \"Authorization: Bearer\n    {access_token}\" on FHIR R4 requests.'\n  demo_authorization_url: https://auth.1uphealthdemo.com/oauth2/authorize/test\n  demo_token_url: https://auth.1uphealthdemo.com/oauth2/token\n  token_refresh: Refreshable (Flexpa directory, \"Token type\"); max auth period \"Indefinitely\"\n  member_verification: Member first name, last name, birth date and member ID, then an emailed authorization code (1upHealth\n    hosted auth app), or the health plan's own IdP / member portal.\n  production_access: Email cms-prod-access@1up.health with a Privacy & Security Attestation Questionnaire, a screen recording\n    against the Demo Health Plan, app terms, privacy policy and contacts; keys are then synced to CMS Health Plan customer\n    environments.\n"
source_yaml_url: https://artifacts.apis.io/zing-health/authentication/zing-health-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- Healthcare
- Health Insurance
- Medicare Advantage
- Health Plans
- Insurance
---
